# System Design & Architecture - Practical Examples
## Real-World Implementations & Complete Scenarios

---

## Table of Contents
1. [Designing Twitter](#designing-twitter)
2. [Designing Uber](#designing-uber)
3. [Designing Netflix](#designing-netflix)
4. [Designing E-Commerce Platform](#designing-e-commerce-platform)
5. [Designing Chat Application](#designing-chat-application)
6. [Database Sharding Implementation](#database-sharding-implementation)
7. [Caching Layer Implementation](#caching-layer-implementation)
8. [Message Queue Implementation](#message-queue-implementation)
9. [Microservices Communication](#microservices-communication)
10. [Disaster Recovery Implementation](#disaster-recovery-implementation)

---

# Designing Twitter

## Requirements Analysis

### Functional Requirements
- Users can post tweets (up to 280 characters)
- Users can follow/unfollow other users
- Users can like tweets
- Users can see home feed (tweets from followed users)
- Users can search tweets
- Users can retweet

### Non-Functional Requirements
- 500M daily active users
- 100M posts per day
- Read-heavy (80% read, 20% write)
- Low latency feed (< 200ms)
- High availability
- Eventual consistency acceptable

### Capacity Estimation

```
Daily Active Users (DAU): 500M
Posts per day: 100M
Post requests per second: 100M / (24 * 3600) = 1,157 RPS

Read requests (5-10x more):
Feed requests: 500M users * 10 feed views/day = 5B reads/day
Feed RPS: 5B / (24 * 3600) = 57,870 RPS

Storage (per year):
Posts: 100M posts/day * 365 * 280 bytes = ~10 PB/year
Media (assumed 50% of posts have images): ~500 PB/year
```

## System Architecture

```
┌─────────────────┐
│   Load Balancer │
└────────┬────────┘
         │
    ┌────┴─────┬─────────┬────────┐
    ▼          ▼         ▼        ▼
┌─────────────────────────────────────┐
│     Web Servers (Stateless)         │
│  ├─ tweet-service                   │
│  ├─ feed-service                    │
│  ├─ user-service                    │
│  └─ search-service                  │
└─────────┬───────────────────────────┘
          │
    ┌─────┼─────┬──────────┐
    ▼     ▼     ▼          ▼
  Cache  Queue  Databases  Search
  Redis  Kafka  (Sharded)  Elastic
         
          ├─► User DB
          ├─► Tweet DB (Sharded)
          ├─► Graph DB (Follow relationships)
          └─► Cache (Redis)
```

## Data Model

### Users Table
```sql
CREATE TABLE users (
    user_id BIGINT PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(255),
    bio TEXT,
    follower_count INT DEFAULT 0,
    following_count INT DEFAULT 0,
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    
    INDEX(username),
    INDEX(created_at)
);
```

### Tweets Table (Sharded by user_id)
```sql
CREATE TABLE tweets (
    tweet_id BIGINT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    content VARCHAR(280) NOT NULL,
    like_count INT DEFAULT 0,
    retweet_count INT DEFAULT 0,
    reply_count INT DEFAULT 0,
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    
    INDEX(user_id, created_at),
    INDEX(created_at),
    FOREIGN KEY(user_id) REFERENCES users(user_id)
);
```

### Follows Table (Graph relationships)
```sql
CREATE TABLE follows (
    follower_id BIGINT NOT NULL,
    following_id BIGINT NOT NULL,
    created_at TIMESTAMP,
    
    PRIMARY KEY(follower_id, following_id),
    INDEX(following_id),
    FOREIGN KEY(follower_id) REFERENCES users(user_id),
    FOREIGN KEY(following_id) REFERENCES users(user_id)
);
```

### Likes Table
```sql
CREATE TABLE likes (
    like_id BIGINT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    tweet_id BIGINT NOT NULL,
    created_at TIMESTAMP,
    
    UNIQUE KEY(user_id, tweet_id),
    INDEX(tweet_id),
    FOREIGN KEY(user_id) REFERENCES users(user_id),
    FOREIGN KEY(tweet_id) REFERENCES tweets(tweet_id)
);
```

## Core Service Implementations

### Tweet Service (Java/Spring)

```java
@Service
@Slf4j
public class TweetService {
    @Autowired
    private TweetRepository tweetRepository;
    
    @Autowired
    private RedisTemplate<String, Tweet> redisTemplate;
    
    @Autowired
    private KafkaTemplate<String, String> kafkaTemplate;
    
    // Post a tweet
    public Tweet postTweet(Long userId, String content) {
        if (content.length() > 280) {
            throw new ValidationException("Tweet exceeds 280 characters");
        }
        
        Tweet tweet = new Tweet();
        tweet.setUserId(userId);
        tweet.setContent(content);
        tweet.setCreatedAt(LocalDateTime.now());
        
        // Save to database
        Tweet saved = tweetRepository.save(tweet);
        
        // Publish event to queue
        kafkaTemplate.send("tweet-events", "tweet_created:" + saved.getTweetId());
        
        log.info("Tweet posted by user: {}", userId);
        return saved;
    }
    
    // Get tweet by ID
    @Cacheable(value = "tweets", key = "#tweetId")
    public Tweet getTweet(Long tweetId) {
        return tweetRepository.findById(tweetId)
            .orElseThrow(() -> new NotFoundException("Tweet not found"));
    }
    
    // Get user timeline (user's tweets)
    public Page<Tweet> getUserTimeline(Long userId, Pageable pageable) {
        return tweetRepository.findByUserIdOrderByCreatedAtDesc(userId, pageable);
    }
    
    // Like a tweet
    @Transactional
    public void likeTweet(Long tweetId, Long userId) {
        Tweet tweet = getTweet(tweetId);
        
        // Check if already liked
        if (likeRepository.existsByTweetIdAndUserId(tweetId, userId)) {
            throw new ValidationException("Already liked this tweet");
        }
        
        Like like = new Like();
        like.setTweetId(tweetId);
        like.setUserId(userId);
        
        likeRepository.save(like);
        
        // Increment like count
        tweet.setLikeCount(tweet.getLikeCount() + 1);
        tweetRepository.save(tweet);
        
        // Invalidate cache
        redisTemplate.delete("tweets:" + tweetId);
        
        // Publish event
        kafkaTemplate.send("like-events", "like_created:" + tweetId);
    }
}
```

### Feed Service (Timeline Generation)

```java
@Service
@Slf4j
public class FeedService {
    @Autowired
    private FollowRepository followRepository;
    
    @Autowired
    private TweetRepository tweetRepository;
    
    @Autowired
    private RedisTemplate<String, List<Tweet>> redisTemplate;
    
    // Get home feed (push model with cache)
    @Cacheable(value = "home_feed", key = "#userId")
    public List<Tweet> getHomeFeed(Long userId, int limit) {
        // Get users that this user follows
        List<Long> followingIds = followRepository.findFollowingIds(userId);
        
        if (followingIds.isEmpty()) {
            return Collections.emptyList();
        }
        
        // Get tweets from following users, ordered by recency
        return tweetRepository.findByUserIdInOrderByCreatedAtDesc(
            followingIds,
            PageRequest.of(0, limit)
        ).getContent();
    }
    
    // Push model: Pre-compute feed when user posts
    public void pushTweetToFollowers(Long tweetId, Long userId) {
        Tweet tweet = tweetRepository.findById(tweetId).orElse(null);
        if (tweet == null) return;
        
        // Get followers of this user
        List<Long> followerIds = followRepository.findFollowerIds(userId);
        
        // For each follower, add tweet to their feed cache
        for (Long followerId : followerIds) {
            String feedKey = "home_feed:" + followerId;
            
            // Get current feed from cache
            List<Tweet> feed = redisTemplate.opsForList().range(feedKey, 0, -1);
            if (feed == null) {
                feed = new ArrayList<>();
            }
            
            // Add new tweet at beginning
            feed.add(0, tweet);
            
            // Keep only last 1000 tweets
            if (feed.size() > 1000) {
                feed = feed.subList(0, 1000);
            }
            
            // Update cache
            redisTemplate.delete(feedKey);
            redisTemplate.opsForList().rightPushAll(feedKey, feed);
            redisTemplate.expire(feedKey, Duration.ofHours(24));
        }
        
        log.info("Pushed tweet {} to {} followers", tweetId, followerIds.size());
    }
    
    // Handle new follow relationship
    @Transactional
    public void handleNewFollow(Long follower, Long following) {
        // Remove old feed cache
        redisTemplate.delete("home_feed:" + follower);
        
        // Next request will recalculate feed
        log.info("User {} following {}, cache invalidated", follower, following);
    }
}
```

### Search Service (Elasticsearch)

```java
@Service
@Slf4j
public class SearchService {
    @Autowired
    private ElasticsearchOperations elasticsearchTemplate;
    
    @Autowired
    private RestHighLevelClient client;
    
    // Index tweet for search
    public void indexTweet(Tweet tweet) {
        // Create Elasticsearch document
        Map<String, Object> doc = new HashMap<>();
        doc.put("tweet_id", tweet.getId());
        doc.put("user_id", tweet.getUserId());
        doc.put("content", tweet.getContent());
        doc.put("created_at", tweet.getCreatedAt());
        doc.put("like_count", tweet.getLikeCount());
        
        // Index in Elasticsearch
        IndexRequest request = new IndexRequest("tweets")
            .id(tweet.getId().toString())
            .source(doc);
        
        try {
            client.index(request, RequestOptions.DEFAULT);
            log.info("Indexed tweet: {}", tweet.getId());
        } catch (IOException e) {
            log.error("Failed to index tweet", e);
        }
    }
    
    // Search tweets
    public List<Tweet> searchTweets(String query, int limit) {
        QueryBuilders.matchQuery("content", query);
        
        SearchRequest searchRequest = new SearchRequest("tweets");
        SearchSourceBuilder sourceBuilder = new SearchSourceBuilder();
        sourceBuilder.query(QueryBuilders.matchQuery("content", query));
        sourceBuilder.size(limit);
        sourceBuilder.sort("created_at", SortOrder.DESC);
        
        searchRequest.source(sourceBuilder);
        
        try {
            SearchResponse response = client.search(searchRequest, RequestOptions.DEFAULT);
            
            return Arrays.stream(response.getHits().getHits())
                .map(hit -> new Tweet(
                    Long.parseLong(hit.getId()),
                    (Long) hit.getSourceAsMap().get("user_id"),
                    (String) hit.getSourceAsMap().get("content")
                ))
                .collect(Collectors.toList());
        } catch (IOException e) {
            log.error("Search failed", e);
            return Collections.emptyList();
        }
    }
    
    // Trending tweets (by engagement)
    public List<TrendingTweet> getTrendingTweets(int limit) {
        SearchRequest request = new SearchRequest("tweets");
        SearchSourceBuilder sourceBuilder = new SearchSourceBuilder();
        
        // Aggregate by hashtag, order by engagement
        AggregationBuilder aggregation = AggregationBuilders
            .terms("trending")
            .field("hashtags")
            .size(limit);
        
        sourceBuilder.aggregation(aggregation);
        sourceBuilder.size(0);
        
        // ... execute and parse ...
        return new ArrayList<>();
    }
}
```

---

# Designing Uber

## Requirements Analysis

### Functional Requirements
- Users can request rides
- Drivers can accept rides
- Real-time location tracking
- Estimated arrival time (ETA)
- Ride history
- Payments

### Non-Functional Requirements
- 100M monthly active users
- 10M daily active riders
- 3M active drivers at peak
- Location updates every 2-4 seconds
- ETA calculation in real-time
- 99.9% availability
- Global scale (multiple cities)

### Capacity Estimation

```
DAU: 10M riders
Ride requests per day: 50M (5 per rider average)
Ride RPS: 50M / (24 * 3600) = 579 RPS

Location updates:
3M drivers * 3 updates/second = 9M location updates/second

ETA calculations:
50M rides * 10 ETA updates per ride = 500M ETAs/day = 5,787 ETA calcs/second
```

## System Architecture

```
┌─────────────────────────────────────────────┐
│           API Gateway (Load Balancer)       │
└───────────────┬─────────────────────────────┘
                │
    ┌───────────┼──────────┬──────────┐
    ▼           ▼          ▼          ▼
Rider Svc   Driver Svc  Location Svc  ETA Svc
(Stateless)  (Stateless) (Real-time)  (ML)
    │           │          │          │
    │           ├──────────┼──────────┤
    │           │          │          │
    └───────────┼──────────┼──────────┘
                │          │
        ┌───────┴──┬───────┴──┐
        ▼          ▼          ▼
   User DB   Location Stream  Message Queue
  (Sharded)  (Kafka/Kinesis)   (Kafka)
             │
             ├─► Real-time
             │   processors
             │
             └─► Location
                 index
```

## Real-Time Location Tracking

### Location Service Implementation

```java
@Service
@Slf4j
public class LocationService {
    
    // Redis for real-time location (sorted set by timestamp)
    @Autowired
    private RedisTemplate<String, String> redisTemplate;
    
    // Kafka for location stream
    @Autowired
    private KafkaTemplate<String, LocationUpdate> kafkaTemplate;
    
    // Update driver location
    public void updateDriverLocation(Long driverId, Double latitude, Double longitude) {
        LocationUpdate update = new LocationUpdate(
            driverId,
            latitude,
            longitude,
            System.currentTimeMillis()
        );
        
        // Store in Redis (latest location)
        String key = "driver_location:" + driverId;
        redisTemplate.opsForValue().set(
            key,
            latitude + "," + longitude,
            Duration.ofMinutes(5)
        );
        
        // Publish to Kafka for stream processing
        kafkaTemplate.send("location-updates", driverId.toString(), update);
        
        // Update geospatial index
        redisTemplate.opsForGeo().add(
            "drivers:locations",
            new Point(longitude, latitude),
            driverId.toString()
        );
    }
    
    // Find nearby drivers (geospatial query)
    public List<Driver> findNearbyDrivers(Double latitude, Double longitude, Double radiusInKm) {
        Circle circle = new Circle(
            new Point(longitude, latitude),
            new Distance(radiusInKm, Metrics.KILOMETERS)
        );
        
        GeoResults<RedisGeoCommands.GeoLocation<String>> results = 
            redisTemplate.opsForGeo().search(
                "drivers:locations",
                circle
            );
        
        return results.getContent().stream()
            .map(r -> {
                Long driverId = Long.parseLong(r.getContent().getName());
                Double distance = r.getDistance().getValue();
                return new Driver(driverId, distance);
            })
            .sorted(Comparator.comparingDouble(Driver::getDistance))
            .limit(10)
            .collect(Collectors.toList());
    }
    
    // Get driver location
    public Location getDriverLocation(Long driverId) {
        String value = redisTemplate.opsForValue().get("driver_location:" + driverId);
        if (value == null) {
            return null;
        }
        
        String[] parts = value.split(",");
        return new Location(
            Double.parseDouble(parts[0]),
            Double.parseDouble(parts[1]),
            System.currentTimeMillis()
        );
    }
}
```

### ETA Calculation Service

```java
@Service
@Slf4j
public class ETAService {
    
    @Autowired
    private LocationService locationService;
    
    @Autowired
    private RouteService routeService;
    
    @Autowired
    private RedisTemplate<String, String> redisTemplate;
    
    // Calculate ETA to pickup
    public ETAResponse calculatePickupETA(Long driverId, Double riderLat, Double riderLon) {
        // Get driver location
        Location driverLoc = locationService.getDriverLocation(driverId);
        
        // Check cache first
        String cacheKey = "eta:" + driverId + ":" + riderLat + ":" + riderLon;
        String cached = redisTemplate.opsForValue().get(cacheKey);
        if (cached != null) {
            return ETAResponse.fromCached(cached);
        }
        
        // Get route from driver to rider
        Route route = routeService.getRoute(
            driverLoc.getLatitude(),
            driverLoc.getLongitude(),
            riderLat,
            riderLon
        );
        
        // Calculate ETA based on current speed and traffic
        int etaSeconds = calculateETASeconds(route);
        
        // Cache for 30 seconds
        ETAResponse response = new ETAResponse(
            etaSeconds,
            route.getDistanceMeters()
        );
        
        redisTemplate.opsForValue().set(
            cacheKey,
            response.toJSON(),
            Duration.ofSeconds(30)
        );
        
        return response;
    }
    
    private int calculateETASeconds(Route route) {
        // Average speed considering traffic
        double trafficSpeed = 40; // km/h (accounting for traffic)
        double distanceKm = route.getDistanceMeters() / 1000.0;
        double timeHours = distanceKm / trafficSpeed;
        
        return (int) (timeHours * 3600);
    }
}
```

### Matching Algorithm

```java
@Service
@Slf4j
public class MatchingService {
    
    @Autowired
    private LocationService locationService;
    
    @Autowired
    private ETAService etaService;
    
    @Autowired
    private RideRepository rideRepository;
    
    @Autowired
    private DriverService driverService;
    
    @Autowired
    private KafkaTemplate<String, String> kafkaTemplate;
    
    // Match rider with driver
    public void matchRiderWithDriver(Long riderId, Double riderLat, Double riderLon) {
        // Find nearby available drivers (within 5km)
        List<Driver> nearbyDrivers = locationService.findNearbyDrivers(
            riderLat, riderLon, 5.0
        );
        
        if (nearbyDrivers.isEmpty()) {
            kafkaTemplate.send("ride-events", "no_drivers_available:" + riderId);
            return;
        }
        
        // Score each driver
        List<DriverScore> scoredDrivers = scoreDrivers(
            riderId,
            riderLat,
            riderLon,
            nearbyDrivers
        );
        
        // Select top driver
        DriverScore topDriver = scoredDrivers.get(0);
        
        // Send ride request to driver
        sendRideRequest(topDriver.getDriverId(), riderId, riderLat, riderLon);
        
        log.info("Matched rider {} with driver {}", riderId, topDriver.getDriverId());
    }
    
    private List<DriverScore> scoreDrivers(Long riderId, Double riderLat, Double riderLon,
                                          List<Driver> nearbyDrivers) {
        return nearbyDrivers.stream()
            .map(driver -> {
                // Get ETA to pickup
                ETAResponse eta = etaService.calculatePickupETA(
                    driver.getDriverId(),
                    riderLat,
                    riderLon
                );
                
                // Check driver rating
                Double driverRating = driverService.getAverageRating(driver.getDriverId());
                
                // Check driver acceptance rate
                Double acceptanceRate = driverService.getAcceptanceRate(driver.getDriverId());
                
                // Calculate score (lower ETA is better, higher rating is better)
                double score = (eta.getEtaSeconds() * 0.5) - (driverRating * 10) 
                             - (acceptanceRate * 5);
                
                return new DriverScore(driver.getDriverId(), score);
            })
            .sorted(Comparator.comparingDouble(DriverScore::getScore))
            .collect(Collectors.toList());
    }
    
    private void sendRideRequest(Long driverId, Long riderId, Double lat, Double lon) {
        // Send push notification to driver
        // Store ride request in database
        // Set timeout: if driver doesn't respond in 30s, try next driver
    }
}
```

---

# Designing Netflix

## Requirements Analysis

### Functional Requirements
- Browse catalog of movies/shows
- Search for content
- Stream videos (adaptive bitrate)
- Manage watchlist
- Track watch history
- Recommend content
- User profiles

### Non-Functional Requirements
- 250M subscribers
- 50% watch daily
- Geographically distributed
- 99.99% availability
- <2 second start time
- Adaptive bitrate (handles varying bandwidth)
- 4K support

### Capacity Estimation

```
DAU: 125M
Videos watched per day: 300M (2-3 per user)
Concurrent viewers at peak: 5M
Stream RPS: 125M/day / (24*3600) = 1,447 RPS
Concurrent streams: 5M * 3 hours average = ~500GB/second throughput needed
```

## System Architecture

```
┌─────────────────────────────────────────────┐
│           CDN (CloudFront/Akamai)           │
│  Global edge locations for video delivery   │
└────────────────────┬────────────────────────┘
                     │
        ┌────────────┼────────────┐
        ▼            ▼            ▼
   API Gateway   Streaming    Recommendation
   (Regional)    Gateway      Engine
        │            │            │
    ┌───┴────┬───────┴──┬────────┴───┐
    ▼        ▼          ▼            ▼
  User   Video       Metadata       ML Models
  Svc    Catalog     Cache          (Spark)
         Svc         (Redis)
    │        │          │            │
    └────┬───┴──────┬───┴────────────┘
         ▼          ▼
    User DB    Content DB
  (Sharded)   (Sharded)
```

## Video Streaming Service

```java
@Service
@Slf4j
public class StreamingService {
    
    @Autowired
    private VideoRepository videoRepository;
    
    @Autowired
    private UserService userService;
    
    @Autowired
    private RedisTemplate<String, String> redisTemplate;
    
    @Autowired
    private KafkaTemplate<String, StreamingEvent> kafkaTemplate;
    
    // Get streaming URL with adaptive bitrate
    public StreamingResponse getStreamUrl(Long userId, Long videoId) {
        // Check user subscription
        User user = userService.getUser(userId);
        if (!user.hasActiveSubscription()) {
            throw new SubscriptionException("Subscription expired");
        }
        
        // Get video
        Video video = videoRepository.findById(videoId)
            .orElseThrow(() -> new NotFoundException("Video not found"));
        
        // Check download availability in user's region
        String region = getUserRegion(userId);
        if (!video.isAvailableInRegion(region)) {
            throw new GeoBlockedException("Content not available in your region");
        }
        
        // Determine optimal bitrate based on user's bandwidth
        int bitrate = determineBitrate(userId);
        
        // Get streaming URL from CDN
        String streamUrl = getCDNStreamUrl(videoId, bitrate, region);
        
        // Record streaming event
        StreamingEvent event = new StreamingEvent(
            userId, videoId, bitrate, region, System.currentTimeMillis()
        );
        kafkaTemplate.send("streaming-events", event);
        
        // Cache for 5 minutes
        String cacheKey = "stream:" + userId + ":" + videoId;
        redisTemplate.opsForValue().set(
            cacheKey,
            streamUrl,
            Duration.ofMinutes(5)
        );
        
        return new StreamingResponse(
            streamUrl,
            bitrate,
            video.getDurationSeconds()
        );
    }
    
    private int determineBitrate(Long userId) {
        // Get user's recent bandwidth measurements
        String bandwidthKey = "user_bandwidth:" + userId;
        String bandwidth = redisTemplate.opsForValue().get(bandwidthKey);
        
        if (bandwidth == null) {
            return 2500; // Default to HD (2.5 Mbps)
        }
        
        int mbps = Integer.parseInt(bandwidth);
        
        // Choose bitrate based on available bandwidth
        if (mbps < 1) return 500;        // 480p
        if (mbps < 3) return 1200;       // 720p
        if (mbps < 8) return 2500;       // 1080p
        return 6000;                      // 4K
    }
    
    private String getCDNStreamUrl(Long videoId, int bitrate, String region) {
        // Determine closest CDN edge location
        String cdn = getCDNForRegion(region);
        
        // Video stored as segments
        // Example: video-123/2500/segment-001.m3u8
        return String.format(
            "https://%s.cdn.netflix.com/videos/%d/%d/playlist.m3u8",
            cdn, videoId, bitrate
        );
    }
    
    // Resume watching
    public ResumeResponse getResumePoint(Long userId, Long videoId) {
        String key = "watch_history:" + userId + ":" + videoId;
        String position = redisTemplate.opsForValue().get(key);
        
        if (position == null) {
            return new ResumeResponse(0, true); // Start from beginning
        }
        
        int seconds = Integer.parseInt(position);
        return new ResumeResponse(seconds, false);
    }
    
    // Record watch progress
    public void recordProgress(Long userId, Long videoId, int secondsWatched) {
        String key = "watch_history:" + userId + ":" + videoId;
        
        // Update in cache
        redisTemplate.opsForValue().set(
            key,
            String.valueOf(secondsWatched),
            Duration.ofDays(30)
        );
        
        // Periodically flush to database
        // This is done in batch to reduce write load
    }
}
```

## Recommendation Engine

```java
@Service
@Slf4j
public class RecommendationService {
    
    @Autowired
    private UserService userService;
    
    @Autowired
    private VideoRepository videoRepository;
    
    @Autowired
    private RedisTemplate<String, String> redisTemplate;
    
    @Autowired
    private MLModelService mlModelService;
    
    // Get personalized recommendations
    @Cacheable(value = "recommendations", key = "#userId")
    public List<Video> getRecommendations(Long userId, int limit) {
        // Get from cache first
        String cacheKey = "recommendations:" + userId;
        String cached = redisTemplate.opsForValue().get(cacheKey);
        
        if (cached != null) {
            return deserializeVideos(cached);
        }
        
        // Get user's watching history
        User user = userService.getUser(userId);
        List<WatchHistory> history = user.getWatchHistory();
        
        // Get user's profile (age, region, preferences)
        UserProfile profile = userService.getUserProfile(userId);
        
        // Call ML model to get recommendations
        List<Video> recommendations = mlModelService.predictNextVideos(
            userId,
            history,
            profile,
            limit * 2 // Get more for filtering
        );
        
        // Filter: remove already watched, apply content restrictions
        recommendations = recommendations.stream()
            .filter(v -> !user.hasWatched(v.getId()))
            .filter(v -> v.isAvailableForUser(profile))
            .limit(limit)
            .collect(Collectors.toList());
        
        // Cache for 1 hour
        redisTemplate.opsForValue().set(
            cacheKey,
            serializeVideos(recommendations),
            Duration.ofHours(1)
        );
        
        log.info("Generated {} recommendations for user {}", recommendations.size(), userId);
        return recommendations;
    }
    
    // Collaborative filtering: "Users who watched X also watched Y"
    public List<Video> getCollaborativeRecommendations(Long videoId, int limit) {
        String key = "collab_rec:" + videoId;
        String cached = redisTemplate.opsForValue().get(key);
        
        if (cached != null) {
            return deserializeVideos(cached);
        }
        
        // Find users who watched this video
        List<Long> userIds = videoRepository.findUsersWhoWatched(videoId);
        
        // Find other videos watched by those users
        List<Video> recommendations = videoRepository.findOtherVideosByUsers(
            userIds, videoId, limit
        );
        
        // Cache for 24 hours (stable recommendations)
        redisTemplate.opsForValue().set(
            key,
            serializeVideos(recommendations),
            Duration.ofHours(24)
        );
        
        return recommendations;
    }
}
```

---

# Designing E-Commerce Platform

## Requirements Analysis

### Functional Requirements
- Browse products
- Search/filter by category, price, rating
- Add to cart
- Place order
- Payment processing
- Track order
- Reviews and ratings
- Wishlist

### Non-Functional Requirements
- 100M monthly users
- 10M daily transactions
- Peak: 100K concurrent users
- <100ms product search
- High availability (99.95%)
- Strong consistency for orders
- Handle flash sales (sudden spike)

### Capacity Estimation

```
DAU: 10M
Transactions per day: 10M
Transaction RPS: 10M / (24*3600) = 115 RPS
Peak RPS (10x): 1,150 RPS

Products in catalog: 100M
Search requests: 1M/day = 12 RPS
Cart operations: 5M/day = 58 RPS
```

## Data Model

```sql
-- Products (replicated to search engine)
CREATE TABLE products (
    product_id BIGINT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    price DECIMAL(10,2) NOT NULL,
    stock_quantity INT NOT NULL,
    category_id INT NOT NULL,
    rating FLOAT DEFAULT 0,
    review_count INT DEFAULT 0,
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    
    INDEX(category_id),
    INDEX(price),
    UNIQUE INDEX(name),
    FULLTEXT INDEX(description)
);

-- Orders (strong consistency required)
CREATE TABLE orders (
    order_id BIGINT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    order_status ENUM('PENDING', 'CONFIRMED', 'SHIPPED', 'DELIVERED'),
    subtotal DECIMAL(10,2) NOT NULL,
    tax DECIMAL(10,2) NOT NULL,
    shipping DECIMAL(10,2) NOT NULL,
    total DECIMAL(10,2) NOT NULL,
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    
    INDEX(user_id),
    INDEX(order_status),
    INDEX(created_at)
);

-- Order Items
CREATE TABLE order_items (
    order_item_id BIGINT PRIMARY KEY,
    order_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    quantity INT NOT NULL,
    unit_price DECIMAL(10,2) NOT NULL,
    
    FOREIGN KEY(order_id) REFERENCES orders(order_id),
    FOREIGN KEY(product_id) REFERENCES products(product_id),
    INDEX(order_id)
);

-- Shopping Cart (non-persistent, in Redis)
-- Key: cart:user_id:product_id
-- Value: quantity
```

## Order Processing Service

```java
@Service
@Slf4j
@Transactional
public class OrderService {
    
    @Autowired
    private OrderRepository orderRepository;
    
    @Autowired
    private ProductRepository productRepository;
    
    @Autowired
    private PaymentService paymentService;
    
    @Autowired
    private KafkaTemplate<String, OrderEvent> kafkaTemplate;
    
    @Autowired
    private RedisTemplate<String, String> redisTemplate;
    
    // Create order from cart
    public Order createOrder(Long userId, CreateOrderRequest request) {
        // Get user's cart
        List<CartItem> cartItems = getCartItems(userId);
        
        if (cartItems.isEmpty()) {
            throw new ValidationException("Cart is empty");
        }
        
        Order order = new Order();
        order.setUserId(userId);
        order.setOrderStatus(OrderStatus.PENDING);
        
        BigDecimal subtotal = BigDecimal.ZERO;
        List<OrderItem> orderItems = new ArrayList<>();
        
        // Process each item
        for (CartItem cartItem : cartItems) {
            Product product = productRepository.findById(cartItem.getProductId())
                .orElseThrow();
            
            // Check stock (with lock to prevent overselling)
            if (product.getStockQuantity() < cartItem.getQuantity()) {
                throw new ValidationException("Insufficient stock for " + product.getName());
            }
            
            // Create order item
            OrderItem orderItem = new OrderItem();
            orderItem.setProductId(product.getId());
            orderItem.setQuantity(cartItem.getQuantity());
            orderItem.setUnitPrice(product.getPrice());
            orderItem.setLineTotal(
                product.getPrice().multiply(new BigDecimal(cartItem.getQuantity()))
            );
            
            orderItems.add(orderItem);
            subtotal = subtotal.add(orderItem.getLineTotal());
            
            // Decrement stock
            product.setStockQuantity(product.getStockQuantity() - cartItem.getQuantity());
            productRepository.save(product);
        }
        
        // Calculate tax and shipping
        BigDecimal tax = subtotal.multiply(new BigDecimal("0.1"));
        BigDecimal shipping = subtotal.compareTo(new BigDecimal(100)) > 0 ?
            BigDecimal.ZERO : new BigDecimal("10");
        
        order.setSubtotal(subtotal);
        order.setTaxAmount(tax);
        order.setShippingCost(shipping);
        order.setTotalAmount(subtotal.add(tax).add(shipping));
        order.setItems(orderItems);
        
        // Save order
        Order savedOrder = orderRepository.save(order);
        
        // Process payment
        try {
            PaymentResponse paymentResponse = paymentService.processPayment(
                userId,
                order.getTotalAmount(),
                request.getPaymentToken()
            );
            
            if (paymentResponse.isSuccessful()) {
                order.setOrderStatus(OrderStatus.CONFIRMED);
                orderRepository.save(order);
                
                // Publish order confirmation event
                kafkaTemplate.send("order-events", new OrderEvent(
                    savedOrder.getId(),
                    "ORDER_CONFIRMED",
                    System.currentTimeMillis()
                ));
                
                // Clear user's cart
                clearCart(userId);
                
                log.info("Order {} created successfully", savedOrder.getId());
            } else {
                // Refund stock
                refundStock(orderItems);
                order.setOrderStatus(OrderStatus.FAILED);
                orderRepository.save(order);
                
                throw new PaymentException("Payment failed: " + paymentResponse.getError());
            }
        } catch (Exception e) {
            // Refund stock on any error
            refundStock(orderItems);
            order.setOrderStatus(OrderStatus.FAILED);
            orderRepository.save(order);
            throw e;
        }
        
        return order;
    }
    
    private List<CartItem> getCartItems(Long userId) {
        // Redis stores cart as hash
        Map<Object, Object> cart = redisTemplate.opsForHash()
            .entries("cart:" + userId);
        
        return cart.entrySet().stream()
            .map(entry -> new CartItem(
                Long.parseLong((String) entry.getKey()),
                Integer.parseInt((String) entry.getValue())
            ))
            .collect(Collectors.toList());
    }
    
    private void clearCart(Long userId) {
        redisTemplate.delete("cart:" + userId);
    }
    
    private void refundStock(List<OrderItem> items) {
        for (OrderItem item : items) {
            Product product = productRepository.findById(item.getProductId()).orElse(null);
            if (product != null) {
                product.setStockQuantity(product.getStockQuantity() + item.getQuantity());
                productRepository.save(product);
            }
        }
    }
}
```

## Search & Product Discovery

```java
@Service
@Slf4j
public class ProductSearchService {
    
    @Autowired
    private ElasticsearchOperations elasticsearchTemplate;
    
    @Autowired
    private RestHighLevelClient client;
    
    @Autowired
    private RedisTemplate<String, String> redisTemplate;
    
    // Complex search with filters
    public Page<Product> search(
            String query,
            List<Integer> categoryIds,
            BigDecimal minPrice,
            BigDecimal maxPrice,
            Float minRating,
            Pageable pageable) {
        
        // Build Elasticsearch query
        BoolQueryBuilder boolQuery = QueryBuilders.boolQuery();
        
        if (query != null && !query.isEmpty()) {
            boolQuery.must(
                QueryBuilders.multiMatchQuery(query)
                    .field("name", 3)        // Higher weight
                    .field("description", 1) // Lower weight
            );
        }
        
        if (!categoryIds.isEmpty()) {
            boolQuery.filter(
                QueryBuilders.termsQuery("category_id", categoryIds)
            );
        }
        
        if (minPrice != null || maxPrice != null) {
            RangeQueryBuilder rangeQuery = QueryBuilders.rangeQuery("price");
            if (minPrice != null) rangeQuery.gte(minPrice);
            if (maxPrice != null) rangeQuery.lte(maxPrice);
            boolQuery.filter(rangeQuery);
        }
        
        if (minRating != null) {
            boolQuery.filter(QueryBuilders.rangeQuery("rating").gte(minRating));
        }
        
        SearchRequest searchRequest = new SearchRequest("products");
        SearchSourceBuilder sourceBuilder = new SearchSourceBuilder();
        sourceBuilder.query(boolQuery);
        sourceBuilder.size(pageable.getPageSize());
        sourceBuilder.from((int) pageable.getOffset());
        sourceBuilder.sort("_score", SortOrder.DESC);
        
        searchRequest.source(sourceBuilder);
        
        try {
            SearchResponse response = client.search(searchRequest, RequestOptions.DEFAULT);
            
            List<Product> products = Arrays.stream(response.getHits().getHits())
                .map(hit -> parseProduct(hit))
                .collect(Collectors.toList());
            
            return new PageImpl<>(
                products,
                pageable,
                response.getHits().getTotalHits().value
            );
        } catch (IOException e) {
            log.error("Search failed", e);
            return Page.empty();
        }
    }
    
    // Get trending products
    public List<Product> getTrendingProducts(int limit) {
        String cacheKey = "trending_products";
        String cached = redisTemplate.opsForValue().get(cacheKey);
        
        if (cached != null) {
            return deserializeProducts(cached);
        }
        
        // Elasticsearch aggregation: products sorted by views/purchases
        SearchRequest request = new SearchRequest("products");
        SearchSourceBuilder sourceBuilder = new SearchSourceBuilder();
        
        sourceBuilder.query(QueryBuilders.matchAllQuery());
        sourceBuilder.size(0);
        
        // Aggregate by popularity (sum of views and purchases)
        AggregationBuilder agg = AggregationBuilders
            .terms("trending")
            .field("product_id")
            .size(limit);
        
        sourceBuilder.aggregation(agg);
        
        // ... execute and parse results ...
        
        // Cache for 6 hours (less frequent update than recommendations)
        // redisTemplate.opsForValue().set(cacheKey, serialized, Duration.ofHours(6));
        
        return new ArrayList<>();
    }
}
```

---

# Implementing Database Sharding

```java
@Service
@Slf4j
public class ShardingService {
    
    // Consistent hashing for shard distribution
    private static final int NUM_SHARDS = 100;
    private final ConsistentHash<Integer> consistentHash = new ConsistentHash<>(NUM_SHARDS);
    
    // Map of shard ID to database connection
    private Map<Integer, DataSource> shardDataSources = new ConcurrentHashMap<>();
    
    // Initialize shards
    @PostConstruct
    public void initializeShards() {
        for (int i = 0; i < NUM_SHARDS; i++) {
            // Initialize connection pool for each shard
            HikariConfig config = new HikariConfig();
            config.setJdbcUrl("jdbc:mysql://shard-" + i + ".db.example.com/ecommerce");
            config.setUsername("root");
            config.setPassword("password");
            config.setMaximumPoolSize(20);
            
            shardDataSources.put(i, new HikariDataSource(config));
        }
    }
    
    // Determine shard for entity
    public int getShardId(Long userId) {
        return consistentHash.getNode(userId.toString());
    }
    
    // Get DataSource for entity
    public DataSource getDataSourceForEntity(Long userId) {
        int shardId = getShardId(userId);
        return shardDataSources.get(shardId);
    }
    
    // Save entity to correct shard
    public void saveUser(Long userId, User user) {
        int shardId = getShardId(userId);
        
        String sql = "INSERT INTO users (user_id, name, email) VALUES (?, ?, ?)";
        try (Connection conn = getDataSourceForEntity(userId).getConnection();
             PreparedStatement stmt = conn.prepareStatement(sql)) {
            
            stmt.setLong(1, userId);
            stmt.setString(2, user.getName());
            stmt.setString(3, user.getEmail());
            stmt.executeUpdate();
            
            log.info("Saved user {} to shard {}", userId, shardId);
        } catch (SQLException e) {
            log.error("Failed to save user to shard", e);
            throw new DatabaseException(e);
        }
    }
    
    // Query from correct shard
    public User getUser(Long userId) {
        int shardId = getShardId(userId);
        
        String sql = "SELECT * FROM users WHERE user_id = ?";
        try (Connection conn = getDataSourceForEntity(userId).getConnection();
             PreparedStatement stmt = conn.prepareStatement(sql)) {
            
            stmt.setLong(1, userId);
            ResultSet rs = stmt.executeQuery();
            
            if (rs.next()) {
                User user = new User();
                user.setId(rs.getLong("user_id"));
                user.setName(rs.getString("name"));
                user.setEmail(rs.getString("email"));
                return user;
            }
        } catch (SQLException e) {
            log.error("Failed to query user from shard", e);
            throw new DatabaseException(e);
        }
        
        throw new NotFoundException("User not found");
    }
    
    // Cross-shard query (inefficient, avoid)
    public List<User> searchUsersByEmail(String emailPrefix) {
        List<User> results = new ArrayList<>();
        
        // Must query all shards
        for (int shardId = 0; shardId < NUM_SHARDS; shardId++) {
            String sql = "SELECT * FROM users WHERE email LIKE ?";
            try (Connection conn = shardDataSources.get(shardId).getConnection();
                 PreparedStatement stmt = conn.prepareStatement(sql)) {
                
                stmt.setString(1, emailPrefix + "%");
                ResultSet rs = stmt.executeQuery();
                
                while (rs.next()) {
                    User user = new User();
                    user.setId(rs.getLong("user_id"));
                    user.setName(rs.getString("name"));
                    user.setEmail(rs.getString("email"));
                    results.add(user);
                }
            } catch (SQLException e) {
                log.error("Failed to query shard {}", shardId, e);
            }
        }
        
        return results;
    }
    
    // Resharding (when adding/removing shards)
    public void reshard() {
        // 1. Add new shards
        // 2. For each entity, calculate new shard
        // 3. If different from current shard, migrate entity
        // 4. This requires downtime or clever version handling
        
        log.warn("Resharding - this is complex operation!");
    }
}

// Consistent Hashing Implementation
class ConsistentHash<N> {
    private final TreeMap<Long, N> ring = new TreeMap<>();
    private final int virtualNodes = 3; // Replicas for better distribution
    
    public ConsistentHash(int nodeCount) {
        // Initialize with nodeCount physical nodes
    }
    
    public N getNode(String key) {
        if (ring.isEmpty()) return null;
        
        long hash = hashFunction(key);
        SortedMap<Long, N> tailMap = ring.tailMap(hash);
        
        if (tailMap.isEmpty()) {
            return ring.firstEntry().getValue();
        }
        
        return tailMap.values().iterator().next();
    }
    
    private long hashFunction(String key) {
        return key.hashCode() & 0xFFFFFFFFL;
    }
}
```

---

# Implementing Caching Layer

```java
@Configuration
@EnableCaching
public class CachingConfiguration {
    
    @Bean
    public CacheManager cacheManager(RedisConnectionFactory factory) {
        RedisCacheConfiguration config = RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofMinutes(10))
            .serializeKeysWith(
                RedisSerializationContext.SerializationPair.fromSerializer(
                    new StringRedisSerializer()
                )
            )
            .serializeValuesWith(
                RedisSerializationContext.SerializationPair.fromSerializer(
                    new GenericJackson2JsonRedisSerializer()
                )
            );
        
        return RedisCacheManager.create(factory);
    }
}

@Service
@Slf4j
public class CachingService {
    
    @Autowired
    private RedisTemplate<String, Object> redisTemplate;
    
    // Multi-level caching pattern
    public Product getProduct(Long productId) {
        // L1: Try local cache
        Product product = getFromLocalCache(productId);
        if (product != null) {
            return product;
        }
        
        // L2: Try Redis
        String redisKey = "product:" + productId;
        Product redisProduct = (Product) redisTemplate.opsForValue().get(redisKey);
        if (redisProduct != null) {
            putInLocalCache(productId, redisProduct);
            return redisProduct;
        }
        
        // L3: Query database
        Product dbProduct = queryDatabase(productId);
        
        // Populate caches
        redisTemplate.opsForValue().set(redisKey, dbProduct, Duration.ofHours(1));
        putInLocalCache(productId, dbProduct);
        
        return dbProduct;
    }
    
    // Cache stampede mitigation (thundering herd)
    public List<PopularProduct> getPopularProducts() {
        String cacheKey = "popular_products";
        
        // Check if cache is being computed (use flag)
        Boolean isComputing = redisTemplate.opsForValue()
            .get("computing:" + cacheKey) != null;
        
        if (isComputing) {
            // Another thread is computing, return stale data or wait
            return getStaleData(cacheKey);
        }
        
        // Try to get cached value
        List<PopularProduct> cached = 
            (List<PopularProduct>) redisTemplate.opsForValue().get(cacheKey);
        
        if (cached != null) {
            return cached;
        }
        
        // Set computing flag (with TTL to prevent deadlock)
        redisTemplate.opsForValue().set("computing:" + cacheKey, "true", Duration.ofSeconds(30));
        
        try {
            // Expensive computation
            List<PopularProduct> result = computePopularProducts();
            
            // Cache result
            redisTemplate.opsForValue().set(cacheKey, result, Duration.ofHours(6));
            
            return result;
        } finally {
            // Remove computing flag
            redisTemplate.delete("computing:" + cacheKey);
        }
    }
    
    // Private methods for local cache (using Caffeine)
    private final LocalCache<Long, Product> localCache = 
        new LocalCache<>(Duration.ofMinutes(5), 1000);
    
    private Product getFromLocalCache(Long productId) {
        return localCache.get(productId);
    }
    
    private void putInLocalCache(Long productId, Product product) {
        localCache.put(productId, product);
    }
}
```

---

# Implementing Message Queue

```java
@Configuration
public class KafkaConfiguration {
    
    @Bean
    public ConsumerFactory<String, OrderEvent> consumerFactory() {
        Map<String, Object> props = new HashMap<>();
        props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
        props.put(ConsumerConfig.GROUP_ID_CONFIG, "order-group");
        props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
        props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, JsonDeserializer.class);
        
        return new DefaultConsumerFactory<>(props);
    }
    
    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, OrderEvent> kafkaListenerContainerFactory() {
        ConcurrentKafkaListenerContainerFactory<String, OrderEvent> factory =
            new ConcurrentKafkaListenerContainerFactory<>();
        factory.setConsumerFactory(consumerFactory());
        factory.setConcurrency(3); // 3 threads
        
        return factory;
    }
    
    @Bean
    public ProducerFactory<String, OrderEvent> producerFactory() {
        Map<String, Object> props = new HashMap<>();
        props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
        props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, JsonSerializer.class);
        props.put(ProducerConfig.ACKS_CONFIG, "all"); // Wait for all replicas
        props.put(ProducerConfig.RETRIES_CONFIG, 3);
        
        return new DefaultProducerFactory<>(props);
    }
    
    @Bean
    public KafkaTemplate<String, OrderEvent> kafkaTemplate() {
        return new KafkaTemplate<>(producerFactory());
    }
}

// Event handlers
@Service
@Slf4j
public class OrderEventHandler {
    
    @Autowired
    private PaymentService paymentService;
    
    @Autowired
    private InventoryService inventoryService;
    
    @Autowired
    private NotificationService notificationService;
    
    @KafkaListener(topics = "order-events", groupId = "payment-group")
    public void handleOrderCreated(OrderEvent event) {
        try {
            log.info("Processing order event: {}", event.getOrderId());
            
            // Process payment
            paymentService.processPayment(event);
            
            // Publish to next topic
            // kafkaTemplate.send("payment-processed", event);
        } catch (Exception e) {
            log.error("Failed to process order event", e);
            // Send to dead letter queue
            // kafkaTemplate.send("order-events-dlq", event);
        }
    }
    
    @KafkaListener(topics = "payment-processed", groupId = "inventory-group")
    public void handlePaymentProcessed(OrderEvent event) {
        try {
            // Reserve inventory
            inventoryService.reserveInventory(event);
        } catch (Exception e) {
            log.error("Failed to reserve inventory", e);
            // Handle error
        }
    }
    
    @KafkaListener(topics = "inventory-reserved", groupId = "notification-group")
    public void handleInventoryReserved(OrderEvent event) {
        try {
            // Send confirmation email
            notificationService.sendOrderConfirmation(event);
        } catch (Exception e) {
            log.error("Failed to send notification", e);
            // Retry logic
        }
    }
}
```

---

# Implementing High Availability

```java
@Configuration
public class HighAvailabilityConfiguration {
    
    // Circuit Breaker pattern
    @Bean
    public CircuitBreaker circuitBreaker() {
        CircuitBreakerConfig config = CircuitBreakerConfig.custom()
            .failureRateThreshold(50)          // Fail after 50% failures
            .waitDurationInOpenState(Duration.ofSeconds(30))
            .recordExceptions(IOException.class, TimeoutException.class)
            .ignoreExceptions(IllegalArgumentException.class)
            .build();
        
        return CircuitBreaker.of("api-breaker", config);
    }
    
    // Retry mechanism
    @Bean
    public Retry retry() {
        RetryConfig config = RetryConfig.custom()
            .maxAttempts(3)
            .waitDuration(Duration.ofMillis(500))
            .intervalFunction(IntervalFunction.ofExponentialBackoff(500, 2))
            .build();
        
        return Retry.of("api-retry", config);
    }
    
    // Rate limiter
    @Bean
    public RateLimiter rateLimiter() {
        RateLimiterConfig config = RateLimiterConfig.custom()
            .limitRefreshPeriod(Duration.ofSeconds(1))
            .limitForPeriod(100)  // 100 requests per second
            .timeoutDuration(Duration.ofSeconds(5))
            .build();
        
        return RateLimiter.of("api-limiter", config);
    }
    
    // Bulkhead (resource isolation)
    @Bean
    public Bulkhead bulkhead() {
        BulkheadConfig config = BulkheadConfig.custom()
            .maxConcurrentCalls(100)
            .maxWaitDuration(Duration.ofSeconds(10))
            .build();
        
        return Bulkhead.of("api-bulkhead", config);
    }
}

@Service
@Slf4j
public class ResilientService {
    
    @Autowired
    private CircuitBreaker circuitBreaker;
    
    @Autowired
    private Retry retry;
    
    // Use resilience patterns
    public Response callExternalService() {
        Supplier<Response> supplier = () -> {
            return externalService.call();
        };
        
        // Decorate with resilience patterns
        Supplier<Response> decorated = Decorators.ofSupplier(supplier)
            .withCircuitBreaker(circuitBreaker)
            .withRetry(retry)
            .withFallback(ex -> handleFallback())
            .decorate();
        
        return decorated.get();
    }
    
    private Response handleFallback() {
        log.warn("Using fallback response");
        return new Response("Fallback data", false);
    }
}

// Monitoring and alerting
@Service
@Slf4j
public class MonitoringService {
    
    @Autowired
    private MeterRegistry meterRegistry;
    
    public void recordLatency(long durationMs, String service) {
        Timer.builder("service.latency")
            .tag("service", service)
            .publishPercentiles(0.5, 0.95, 0.99)
            .register(meterRegistry)
            .record(durationMs, TimeUnit.MILLISECONDS);
    }
    
    public void recordError(String service, String error) {
        Counter.builder("service.errors")
            .tag("service", service)
            .tag("error", error)
            .register(meterRegistry)
            .increment();
    }
}
```

This comprehensive guide covers all major system design patterns and real-world implementations! 🚀
