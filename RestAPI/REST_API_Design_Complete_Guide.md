# REST API Design - Complete Revision Guide
## RESTful Principles, Design Patterns, Best Practices & Security

---

## Table of Contents
1. [REST Fundamentals](#rest-fundamentals)
2. [HTTP Methods & Status Codes](#http-methods--status-codes)
3. [Resource-Oriented Design](#resource-oriented-design)
4. [API Endpoints Design](#api-endpoints-design)
5. [Request & Response Format](#request--response-format)
6. [Error Handling](#error-handling)
7. [Versioning Strategies](#versioning-strategies)
8. [Authentication & Authorization](#authentication--authorization)
9. [Rate Limiting & Throttling](#rate-limiting--throttling)
10. [API Documentation](#api-documentation)
11. [Caching Strategies](#caching-strategies)
12. [Security Best Practices](#security-best-practices)

---

# REST Fundamentals

## What is REST?

**REST** (Representational State Transfer) is an architectural style for designing networked applications. It uses HTTP requests to perform CRUD operations on resources.

### REST Principles

```
┌─────────────────────────────────────────┐
│      REST Architectural Constraints     │
├─────────────────────────────────────────┤
│                                         │
│ 1. Client-Server Architecture           │
│    Separation of concerns               │
│                                         │
│ 2. Statelessness                        │
│    Server doesn't store client context  │
│                                         │
│ 3. Uniform Interface                    │
│    Consistent resource identification   │
│                                         │
│ 4. Cacheability                         │
│    Responses can be cached              │
│                                         │
│ 5. Layered System                       │
│    Multiple layers for scalability      │
│                                         │
│ 6. Code on Demand (Optional)            │
│    Server can extend client             │
│                                         │
└─────────────────────────────────────────┘
```

### REST vs Other API Styles

```
REST                          SOAP                      GraphQL
────────────────────────────────────────────────────────────────
Resources-based               Action-based              Query-based
HTTP methods for operations   XML-based protocol       Single endpoint
Simple and lightweight        Complex                   Flexible query
Cacheable                     Less cacheable            Flexible responses
Stateless                     Can be stateful          Over/Under fetching
```

---

# HTTP Methods & Status Codes

## HTTP Methods (Verbs)

```
GET         Retrieve resource (safe, idempotent)
POST        Create new resource
PUT         Replace entire resource (idempotent)
PATCH       Partial update to resource
DELETE      Delete resource (idempotent)
HEAD        Like GET but no response body
OPTIONS     Describe communication options
```

### Detailed HTTP Methods

```
GET /users/123
├─ Safe: Yes (doesn't modify data)
├─ Idempotent: Yes (same result each call)
└─ Cacheable: Yes
   Purpose: Retrieve user with ID 123

POST /users
├─ Safe: No (creates new data)
├─ Idempotent: No (each call creates new resource)
└─ Cacheable: No
   Purpose: Create new user

PUT /users/123
├─ Safe: No (modifies data)
├─ Idempotent: Yes (replacing same resource)
└─ Cacheable: No
   Purpose: Replace entire user 123

PATCH /users/123
├─ Safe: No (modifies data)
├─ Idempotent: Maybe (depends on operation)
└─ Cacheable: No
   Purpose: Partially update user 123

DELETE /users/123
├─ Safe: No (deletes data)
├─ Idempotent: Yes (deleting twice = same result)
└─ Cacheable: No
   Purpose: Delete user 123
```

## HTTP Status Codes

### 2xx Success

```
200 OK
    Standard successful response
    GET /users/123 → Returns user data
    POST /users → Returns created user
    PUT /users/123 → Returns updated user

201 Created
    Resource successfully created
    POST /users → Returns new user with Location header
    Location: /users/456

202 Accepted
    Request accepted but processing not complete
    POST /orders → Order received, processing asynchronously
    Returns: Status endpoint to check progress

204 No Content
    Successful response with no body
    DELETE /users/123 → Deletion confirmed
    PATCH /settings → Settings updated
```

### 3xx Redirection

```
301 Moved Permanently
    Resource permanently moved
    GET /users-list → Redirect to /users
    Client should update bookmarks

302 Found (Temporary Redirect)
    Temporary redirect
    GET /latest-posts → Redirect to /posts?sort=newest
    
304 Not Modified
    Resource hasn't changed since last request
    GET /data (with If-Modified-Since header)
    → Saves bandwidth
```

### 4xx Client Error

```
400 Bad Request
    Invalid request syntax
    POST /users with invalid JSON
    Missing required fields

401 Unauthorized
    Authentication required/failed
    GET /admin without valid token
    Invalid or expired credentials

403 Forbidden
    Authenticated but not authorized
    GET /admin as regular user
    Authenticated but insufficient permissions

404 Not Found
    Resource doesn't exist
    GET /users/999 (user 999 doesn't exist)
    DELETE /posts/1 (post already deleted)

409 Conflict
    Request conflicts with current state
    PUT /users/123 with outdated version
    POST with duplicate email

429 Too Many Requests
    Rate limit exceeded
    Too many API calls in time window
    Include: Retry-After header
```

### 5xx Server Error

```
500 Internal Server Error
    Server encountered unexpected error
    Unhandled exception in code
    Database connection failed

501 Not Implemented
    Feature not yet implemented
    POST /experimental-feature

502 Bad Gateway
    Invalid response from upstream server
    API Gateway communication issue

503 Service Unavailable
    Server temporarily unavailable
    Database maintenance
    High load/auto-scaling
```

### Status Code Decision Tree

```
Was request successful?
├─ Yes
│  ├─ Resource created? → 201 Created
│  ├─ No response body? → 204 No Content
│  ├─ Processing async? → 202 Accepted
│  └─ Default → 200 OK
│
└─ No, client error?
   ├─ Malformed request? → 400 Bad Request
   ├─ Not authenticated? → 401 Unauthorized
   ├─ Not authorized? → 403 Forbidden
   ├─ Resource not found? → 404 Not Found
   ├─ Duplicate/conflict? → 409 Conflict
   ├─ Rate limited? → 429 Too Many Requests
   └─ Server error → 5xx
```

---

# Resource-Oriented Design

## Core Concepts

A **resource** is any entity your API exposes (users, posts, comments, products, etc.).

### Resources vs Operations

```
❌ RPC-Style (Operation-Oriented)
GET  /getUser?id=123
GET  /fetchPost?postId=456
POST /createOrder
POST /deleteComment

✅ REST-Style (Resource-Oriented)
GET    /users/123
GET    /posts/456
POST   /orders
DELETE /comments/789
```

### Resource Identification

```
Resource          Collection Endpoint    Item Endpoint
────────────────────────────────────────────────────────
Users             /users                 /users/{id}
Posts             /posts                 /posts/{id}
Comments          /comments              /comments/{id}
Products          /products              /products/{id}
Orders            /orders                /orders/{id}
```

### Resource Relationships

```
Nested Resources (for relationship clarity):
GET    /users/123/posts              Get user 123's posts
GET    /users/123/posts/456          Get post 456 of user 123
POST   /users/123/posts              Create post for user 123
GET    /posts/456/comments           Get comments on post 456
POST   /posts/456/comments           Add comment to post 456

Flat Resources (simpler, more flexible):
GET    /posts?user_id=123            Get posts filtered by user
GET    /comments?post_id=456         Get comments filtered by post
POST   /comments (with post_id in body)

Best Practice: Use nested for hierarchical relationships
              Use flat for flexible filtering
```

### Resource State Representation

```
Resource at /users/123:
{
    "id": 123,
    "username": "alice",
    "email": "alice@example.com",
    "profile": {
        "first_name": "Alice",
        "last_name": "Smith",
        "avatar_url": "https://..."
    },
    "created_at": "2024-01-15T10:30:00Z",
    "updated_at": "2024-11-05T13:30:00Z",
    "_links": {
        "self": { "href": "/users/123" },
        "posts": { "href": "/users/123/posts" }
    }
}
```

---

# API Endpoints Design

## Naming Conventions

### Resource Names (Plural)

```
✅ Correct
GET    /users
POST   /users
GET    /users/123
PUT    /users/123
DELETE /users/123

❌ Incorrect (singular names)
GET    /user
POST   /user
GET    /user/123

✅ Exceptions (collective nouns)
GET /search
GET /settings
GET /dashboard
POST /login
POST /logout
POST /export
```

### Consistent Naming

```
✅ Good (consistent naming)
/users                 /posts                /comments
/users/123             /posts/456            /comments/789
/users/123/profile     /posts/456/content    /comments/789/replies
/users/123/settings    /posts/456/reactions  /comments/789/votes

✅ Good (hierarchical relationships)
/users/123/posts       (user's posts)
/users/123/friends     (user's friends)
/posts/456/comments    (post's comments)
/posts/456/author      (post's author)

❌ Avoid (inconsistent)
/user/123
/getUserById/123
/fetch-posts
/getPostsByUserId
/create_order
```

### Common Resource Patterns

```
Collection Operations
GET    /users                          List all users (paginated)
POST   /users                          Create new user

Item Operations  
GET    /users/123                      Get specific user
PUT    /users/123                      Replace entire user
PATCH  /users/123                      Partially update user
DELETE /users/123                      Delete user

Filtered Collections
GET    /users?status=active            Filter by status
GET    /users?role=admin               Filter by role
GET    /posts?tag=technology           Filter by tag
GET    /orders?date_from=2024-01-01    Date range filter

Sorted Collections
GET    /users?sort=username            Sort ascending
GET    /users?sort=-created_at         Sort descending
GET    /users?sort=role,username       Multiple sort fields

Paginated Collections
GET    /users?page=2&limit=50          Offset-based pagination
GET    /users?offset=100&limit=50      Explicit offset
GET    /posts?cursor=abc123            Cursor-based pagination

Search
GET    /posts/search?q=rest+api        Text search
GET    /users?search=john              Search in resource

Actions/Sub-Resources
POST   /users/123/avatar               Upload avatar
POST   /orders/123/cancel              Cancel order
POST   /posts/456/publish              Publish post
GET    /reports/123/export             Export report
```

---

# Request & Response Format

## Request Structure

### Request Headers

```
GET /users/123 HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
Content-Type: application/json
Accept: application/json
Accept-Encoding: gzip, deflate
User-Agent: MyApp/1.0
X-Request-ID: uuid-1234-5678
X-API-Version: 1.0
```

### Common Headers

```
Authorization       OAuth2 token, Basic auth, API key
Content-Type        application/json (default for REST)
Accept              Desired response format
Accept-Encoding     gzip, deflate (response compression)
Accept-Language     Preferred language
User-Agent          Client identification
X-Request-ID        Request correlation ID
X-API-Version       API version preference
If-Modified-Since   Return 304 if unchanged
If-None-Match       ETag-based caching
```

### Request Body

```json
POST /users
Content-Type: application/json

{
    "username": "alice",
    "email": "alice@example.com",
    "password": "secure_password_123",
    "profile": {
        "first_name": "Alice",
        "last_name": "Smith",
        "bio": "Software developer"
    }
}

PUT /users/123
Content-Type: application/json

{
    "username": "alice_updated",
    "email": "alice.new@example.com",
    "profile": {
        "first_name": "Alice",
        "last_name": "Smith",
        "bio": "Senior developer"
    }
}

PATCH /users/123
Content-Type: application/json

{
    "profile": {
        "bio": "Updated bio only"
    }
}
```

## Response Structure

### Successful Response (200 OK)

```json
{
    "data": {
        "id": 123,
        "username": "alice",
        "email": "alice@example.com",
        "created_at": "2024-01-15T10:30:00Z"
    },
    "meta": {
        "timestamp": "2024-11-05T13:30:00Z",
        "request_id": "uuid-1234-5678"
    }
}
```

### Collection Response with Pagination

```json
{
    "data": [
        {
            "id": 1,
            "username": "alice",
            "email": "alice@example.com"
        },
        {
            "id": 2,
            "username": "bob",
            "email": "bob@example.com"
        }
    ],
    "pagination": {
        "page": 1,
        "limit": 50,
        "total": 150,
        "pages": 3,
        "has_next": true,
        "has_prev": false
    },
    "meta": {
        "timestamp": "2024-11-05T13:30:00Z",
        "request_id": "uuid-1234-5678"
    }
}
```

### Error Response (4xx/5xx)

```json
{
    "error": {
        "code": "VALIDATION_ERROR",
        "message": "Request validation failed",
        "status": 400,
        "details": [
            {
                "field": "email",
                "message": "Email is not valid",
                "code": "INVALID_EMAIL"
            },
            {
                "field": "username",
                "message": "Username is required",
                "code": "REQUIRED_FIELD"
            }
        ]
    },
    "meta": {
        "timestamp": "2024-11-05T13:30:00Z",
        "request_id": "uuid-1234-5678"
    }
}
```

### Response Headers

```
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 1234
Cache-Control: public, max-age=300
ETag: "33a64df551425fcc55e4d42a148795d9f25f89d4"
Last-Modified: Wed, 05 Nov 2024 13:30:00 GMT
X-Rate-Limit-Limit: 1000
X-Rate-Limit-Remaining: 999
X-Rate-Limit-Reset: 1730798400
X-Request-ID: uuid-1234-5678
Link: </users?page=2>; rel="next", </users?page=0>; rel="first"
```

---

# Error Handling

## Standardized Error Responses

### Error Object Structure

```json
{
    "error": {
        "code": "UNIQUE_CONSTRAINT_VIOLATION",
        "message": "Email already exists",
        "status": 409,
        "timestamp": "2024-11-05T13:30:00Z",
        "path": "/users",
        "request_id": "uuid-1234-5678",
        "details": {
            "field": "email",
            "value": "alice@example.com",
            "constraint": "UNIQUE"
        },
        "help_url": "https://docs.example.com/errors/UNIQUE_CONSTRAINT_VIOLATION"
    }
}
```

### Common Error Codes

```
CLIENT ERRORS (4xx)
────────────────────────────────────────
VALIDATION_ERROR              Invalid input
INVALID_EMAIL                 Email format invalid
REQUIRED_FIELD                Missing required field
INVALID_PHONE                 Invalid phone number
PASSWORD_TOO_WEAK            Password doesn't meet requirements
UNIQUE_CONSTRAINT_VIOLATION   Duplicate value
RESOURCE_NOT_FOUND           Resource doesn't exist
UNAUTHORIZED                 Authentication required
FORBIDDEN                    Insufficient permissions
INVALID_API_KEY              Invalid API key
RATE_LIMIT_EXCEEDED          Too many requests
INVALID_REQUEST_BODY         Malformed JSON
INVALID_CONTENT_TYPE         Wrong content type
UNSUPPORTED_MEDIA_TYPE       Unsupported media type
METHOD_NOT_ALLOWED           Wrong HTTP method
CONFLICT                     Request conflicts with state

SERVER ERRORS (5xx)
────────────────────────────────────────
INTERNAL_SERVER_ERROR        Unexpected error
DATABASE_ERROR               Database operation failed
SERVICE_UNAVAILABLE          Service temporarily unavailable
EXTERNAL_SERVICE_ERROR       Third-party service failed
TIMEOUT                      Request timeout
```

### Error Response Examples

```json
// 400 Bad Request
{
    "error": {
        "code": "VALIDATION_ERROR",
        "message": "Request validation failed",
        "status": 400,
        "details": [
            {
                "field": "age",
                "message": "Age must be at least 18",
                "value": 16
            }
        ]
    }
}

// 401 Unauthorized
{
    "error": {
        "code": "UNAUTHORIZED",
        "message": "Invalid or expired token",
        "status": 401,
        "timestamp": "2024-11-05T13:30:00Z"
    }
}

// 403 Forbidden
{
    "error": {
        "code": "FORBIDDEN",
        "message": "You don't have permission to access this resource",
        "status": 403
    }
}

// 404 Not Found
{
    "error": {
        "code": "RESOURCE_NOT_FOUND",
        "message": "User with ID 999 not found",
        "status": 404
    }
}

// 429 Too Many Requests
{
    "error": {
        "code": "RATE_LIMIT_EXCEEDED",
        "message": "Too many requests. Try again in 60 seconds",
        "status": 429,
        "retry_after": 60
    }
}

// 500 Internal Server Error
{
    "error": {
        "code": "INTERNAL_SERVER_ERROR",
        "message": "An unexpected error occurred",
        "status": 500,
        "request_id": "uuid-1234-5678",
        "timestamp": "2024-11-05T13:30:00Z"
    }
}
```

---

# Versioning Strategies

## API Versioning Approaches

### 1. URL Path Versioning (Most Common)

```
GET    /v1/users                Current version
GET    /v2/users                New version
GET    /v3/users                Latest version

Usage: Clear and explicit
Pros:  - Clear in logs and monitoring
       - Easy to track
       - Simple routing
Cons:  - Duplicates code
       - URL cluttering
```

### 2. Header Versioning

```
GET /users
X-API-Version: 1.0

OR

GET /users
Accept: application/vnd.example.v1+json

Usage: Behind the scenes
Pros:  - Clean URLs
       - Semantic versioning
Cons:  - Not visible in URL
       - Harder to debug
```

### 3. Query Parameter Versioning

```
GET /users?api_version=1.0
GET /users?v=2

Usage: Backward compatibility
Pros:  - Optional switching
       - Clean base URLs
Cons:  - Easily missed
       - Can be inconsistent
```

### 4. Accept Header (Content Negotiation)

```
GET /users
Accept: application/json;version=1
Accept: application/vnd.example+json;version=2

Usage: Standard HTTP approach
Pros:  - RESTful
       - Flexible
Cons:  - Complex
       - Not user-friendly
```

## Version Migration Strategy

```
API Versioning Timeline
────────────────────────────────────────────

v1.0: Initial release
├─ Public release date: 2024-01-01
├─ Supported until: 2026-01-01
└─ GET /v1/users

v2.0: Major changes
├─ Announcement: 2024-06-01 (6 months notice)
├─ Beta: 2024-09-01
├─ Public: 2024-10-01
├─ v1 parallel: 2024-10-01 to 2026-01-01
└─ GET /v2/users

v1.0 Deprecation
├─ Deprecation notice: 2024-10-01
├─ Final date: 2026-01-01
└─ 15 months total support

Migration Guide
├─ Document breaking changes
├─ Provide migration examples
└─ Offer support during transition
```

---

# Authentication & Authorization

## Authentication Methods

### 1. API Key Authentication

```
Simple, suitable for public/read-only APIs

Request:
GET /users
Authorization: ApiKey sk_live_abc123xyz789

Implementation (Spring):
@Configuration
public class ApiKeyAuthConfig {
    @Bean
    public AuthenticationProvider apiKeyAuthProvider() {
        return new ApiKeyAuthenticationProvider();
    }
}

@RestController
public class UsersController {
    @GetMapping("/users")
    public ResponseEntity<List<User>> getUsers(
            @RequestHeader("Authorization") String apiKey) {
        // Validate API key
        if (!isValidApiKey(apiKey)) {
            return ResponseEntity.status(401).build();
        }
        // Return users
    }
}

Pros:  - Simple
       - No session needed
Cons:  - Less secure
       - Can't revoke quickly
       - No user context
```

### 2. Bearer Token (JWT - JSON Web Token)

```
Most common for modern APIs

Request:
GET /users
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

JWT Structure:
Header.Payload.Signature

Header: { "alg": "HS256", "typ": "JWT" }
Payload: {
    "sub": "user123",
    "username": "alice",
    "email": "alice@example.com",
    "roles": ["user", "admin"],
    "iat": 1730798400,
    "exp": 1730884800
}
Signature: HMACSHA256(base64(header) + "." + base64(payload), secret)

Implementation (Spring Security + JWT):
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .csrf().disable()
            .exceptionHandling()
                .authenticationEntryPoint(new BearerTokenAuthenticationEntryPoint())
            .and()
            .authorizeRequests()
                .antMatchers("/auth/login", "/auth/register").permitAll()
                .anyRequest().authenticated()
            .and()
            .oauth2ResourceServer()
                .jwt();
        return http.build();
    }
}

@RestController
@RequestMapping("/users")
public class UsersController {
    @GetMapping
    @PreAuthorize("hasRole('USER')")
    public ResponseEntity<List<User>> getUsers() {
        // JWT already validated by Spring Security
        return ResponseEntity.ok(userService.getAllUsers());
    }
}

Pros:  - Secure
       - Stateless
       - Standard
Cons:  - Can't revoke quickly
       - Token size
```

### 3. OAuth 2.0

```
Industry standard for third-party authorization

Flow: Authorization Code Flow
1. User clicks "Login with Google"
2. Redirect to: https://accounts.google.com/o/oauth2/v2/auth
   ?client_id=YOUR_CLIENT_ID
   &redirect_uri=https://api.example.com/auth/callback
   &scope=openid email profile
   &state=random_state_123
3. User grants permission
4. Google redirects to: /auth/callback?code=AUTHORIZATION_CODE&state=random_state_123
5. Exchange code for token (backend):
   POST https://oauth2.googleapis.com/token
   {
       "client_id": "YOUR_CLIENT_ID",
       "client_secret": "YOUR_CLIENT_SECRET",
       "code": "AUTHORIZATION_CODE",
       "redirect_uri": "https://api.example.com/auth/callback"
   }
6. Receive access token
7. Use token in API calls

Implementation (Spring Security + OAuth2):
@Configuration
@EnableOAuth2Client
public class OAuth2Config {
    @Bean
    public OAuth2RestTemplate oauth2RestTemplate(
            OAuth2ClientContext oauth2ClientContext,
            OAuth2ProtectedResourceDetails resource) {
        return new OAuth2RestTemplate(resource, oauth2ClientContext);
    }
}

Pros:  - Industry standard
       - Third-party integration
       - User doesn't share password
Cons:  - Complex
       - Multiple steps
```

### 4. Session-Based (Cookies)

```
Traditional web application approach

Request:
POST /login
{
    "username": "alice",
    "password": "secure_123"
}

Response:
Set-Cookie: JSESSIONID=abc123xyz; Path=/; HttpOnly; Secure

Subsequent requests:
GET /users
Cookie: JSESSIONID=abc123xyz

Implementation:
@RestController
public class AuthController {
    @PostMapping("/login")
    public ResponseEntity<?> login(
            @RequestBody LoginRequest request,
            HttpSession session) {
        User user = userService.authenticate(request.getUsername(), request.getPassword());
        if (user == null) {
            return ResponseEntity.status(401).build();
        }
        session.setAttribute("user", user);
        return ResponseEntity.ok(new LoginResponse(user));
    }
    
    @GetMapping("/users")
    public ResponseEntity<List<User>> getUsers(HttpSession session) {
        User user = (User) session.getAttribute("user");
        if (user == null) {
            return ResponseEntity.status(401).build();
        }
        return ResponseEntity.ok(userService.getAllUsers());
    }
}

Pros:  - Simple
       - Server-side revocation
       - Built-in protection
Cons:  - Requires session storage
       - Not ideal for mobile/SPAs
       - Scaling challenges
```

## Authorization (Access Control)

### Role-Based Access Control (RBAC)

```
Users have roles, roles have permissions

Implementation:
@RestController
@RequestMapping("/admin")
public class AdminController {
    @GetMapping("/users")
    @PreAuthorize("hasRole('ADMIN')")
    public ResponseEntity<List<User>> getUsers() {
        return ResponseEntity.ok(userService.getAllUsers());
    }
    
    @DeleteMapping("/users/{id}")
    @PreAuthorize("hasRole('ADMIN')")
    public ResponseEntity<Void> deleteUser(@PathVariable Long id) {
        userService.deleteUser(id);
        return ResponseEntity.noContent().build();
    }
    
    @PostMapping("/users")
    @PreAuthorize("hasRole('ADMIN') or hasRole('MODERATOR')")
    public ResponseEntity<User> createUser(@RequestBody User user) {
        return ResponseEntity.status(201).body(userService.createUser(user));
    }
}

Database Schema:
users          roles          permissions        user_roles
─────────      ─────────      ──────────────     ──────────
id             id             id                 user_id
username       name           name               role_id
email          description    description
password       
```

### Permission-Based Access Control

```
@RestController
public class PostsController {
    @DeleteMapping("/posts/{id}")
    @PreAuthorize("@postSecurity.canDelete(#id, authentication.principal.id)")
    public ResponseEntity<Void> deletePost(@PathVariable Long id) {
        postService.deletePost(id);
        return ResponseEntity.noContent().build();
    }
}

@Component
public class PostSecurity {
    @Autowired
    private PostService postService;
    
    public boolean canDelete(Long postId, Long userId) {
        Post post = postService.getPost(postId);
        return post.getAuthorId().equals(userId) || isAdmin(userId);
    }
    
    private boolean isAdmin(Long userId) {
        // Check user roles
    }
}
```

---

# Rate Limiting & Throttling

## Rate Limiting Strategies

### 1. Token Bucket Algorithm

```
Implementation concept:
- Bucket has max tokens (e.g., 100)
- Tokens refill at constant rate (e.g., 10/sec)
- Each request costs 1 token
- If bucket empty, request rejected

Timeline:
Time    Bucket  Action
─────────────────────────────
0:00    100     Request (take 1) → 99
0:01    100     Refill to max, Request → 99
0:10    91      Request → 90
0:11    90      Request → 89
```

### 2. Sliding Window Log

```
Record timestamp of each request
Keep timestamps in sliding window (e.g., 1 minute)
Count requests in window
Reject if exceeds limit

Timeline:
Limit: 100 requests per minute

Request 1: 0:00:01 ✓ (1 request)
Request 50: 0:00:30 ✓ (50 requests)
Request 100: 0:00:59 ✓ (100 requests)
Request 101: 0:01:00 ✗ REJECTED (would be 101)
Request 101: 0:01:01 ✓ (window slides, oldest removed)
```

### Implementation Example

```java
// Spring Boot Rate Limiting
@Configuration
public class RateLimitingConfig {
    @Bean
    public RateLimiter rateLimiter() {
        return RateLimiter.create(10.0);  // 10 requests per second
    }
}

@RestController
@RequestMapping("/api")
public class RateLimitedController {
    @Autowired
    private RateLimiter rateLimiter;
    
    @GetMapping("/data")
    public ResponseEntity<?> getData() {
        if (!rateLimiter.tryAcquire()) {
            return ResponseEntity
                .status(429)
                .header("Retry-After", "1")
                .body("Too many requests");
        }
        return ResponseEntity.ok("Your data");
    }
}

// Per-user rate limiting
@Component
public class PerUserRateLimiter {
    private final Map<String, RateLimiter> limiters = new ConcurrentHashMap<>();
    
    public boolean allowRequest(String userId) {
        RateLimiter limiter = limiters.computeIfAbsent(
            userId,
            k -> RateLimiter.create(10.0)  // 10 req/sec per user
        );
        return limiter.tryAcquire();
    }
}

@RestController
@RequestMapping("/api")
public class ProtectedController {
    @Autowired
    private PerUserRateLimiter rateLimiter;
    
    @GetMapping("/users")
    public ResponseEntity<?> getUsers(
            @RequestHeader("Authorization") String token) {
        String userId = extractUserId(token);
        
        if (!rateLimiter.allowRequest(userId)) {
            return ResponseEntity
                .status(429)
                .header("X-Rate-Limit-Limit", "10")
                .header("X-Rate-Limit-Remaining", "0")
                .header("X-Rate-Limit-Reset", getResetTime())
                .body("Rate limit exceeded");
        }
        return ResponseEntity.ok(getAllUsers());
    }
}
```

### Rate Limit Headers

```
Response Headers:
X-Rate-Limit-Limit:     1000    // Max requests in window
X-Rate-Limit-Remaining: 999     // Remaining requests
X-Rate-Limit-Reset:     1730884800  // Unix timestamp when limit resets
Retry-After:            60      // Seconds to wait before retry (on 429)

Example 429 Response:
HTTP/1.1 429 Too Many Requests
X-Rate-Limit-Limit: 1000
X-Rate-Limit-Remaining: 0
X-Rate-Limit-Reset: 1730884800
Retry-After: 60

{
    "error": {
        "code": "RATE_LIMIT_EXCEEDED",
        "message": "API rate limit exceeded. Retry after 60 seconds",
        "retry_after": 60
    }
}
```

---

# API Documentation

## OpenAPI/Swagger Documentation

### Annotating Endpoints

```java
@RestController
@RequestMapping("/api/v1/users")
@Api(value = "User Management", description = "Operations for managing users")
public class UsersController {
    
    @GetMapping
    @ApiOperation(value = "List all users", 
                  notes = "Returns paginated list of users",
                  response = UserResponse[].class)
    @ApiResponses(value = {
        @ApiResponse(code = 200, message = "Successfully retrieved users"),
        @ApiResponse(code = 401, message = "Unauthorized"),
        @ApiResponse(code = 500, message = "Internal server error")
    })
    public ResponseEntity<Page<UserResponse>> listUsers(
            @ApiParam(value = "Page number (0-indexed)", example = "0")
            @RequestParam(defaultValue = "0") int page,
            
            @ApiParam(value = "Page size", example = "20")
            @RequestParam(defaultValue = "20") int size) {
        
        return ResponseEntity.ok(userService.getUsers(page, size));
    }
    
    @PostMapping
    @ApiOperation(value = "Create new user", response = UserResponse.class)
    @ApiResponses(value = {
        @ApiResponse(code = 201, message = "User created successfully"),
        @ApiResponse(code = 400, message = "Validation error"),
        @ApiResponse(code = 409, message = "User already exists")
    })
    public ResponseEntity<UserResponse> createUser(
            @Valid @RequestBody CreateUserRequest request) {
        
        User user = userService.createUser(request);
        return ResponseEntity
            .status(201)
            .body(UserResponse.from(user));
    }
    
    @GetMapping("/{id}")
    @ApiOperation(value = "Get user by ID", response = UserResponse.class)
    @ApiResponses(value = {
        @ApiResponse(code = 200, message = "User found"),
        @ApiResponse(code = 404, message = "User not found")
    })
    public ResponseEntity<UserResponse> getUser(
            @ApiParam(value = "User ID", required = true, example = "123")
            @PathVariable Long id) {
        
        return userService.findById(id)
            .map(user -> ResponseEntity.ok(UserResponse.from(user)))
            .orElse(ResponseEntity.notFound().build());
    }
}
```

### Generated Documentation

```yaml
openapi: 3.0.0
info:
  title: User Management API
  version: 1.0.0
  description: API for managing users

paths:
  /api/v1/users:
    get:
      summary: List all users
      operationId: listUsers
      parameters:
        - name: page
          in: query
          schema:
            type: integer
            default: 0
        - name: size
          in: query
          schema:
            type: integer
            default: 20
      responses:
        '200':
          description: Successfully retrieved users
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/UserList'
        '401':
          description: Unauthorized
        '500':
          description: Internal server error
    
    post:
      summary: Create new user
      operationId: createUser
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateUserRequest'
      responses:
        '201':
          description: User created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/UserResponse'
        '400':
          description: Validation error
        '409':
          description: User already exists

components:
  schemas:
    CreateUserRequest:
      type: object
      required:
        - username
        - email
        - password
      properties:
        username:
          type: string
          minLength: 3
          maxLength: 50
        email:
          type: string
          format: email
        password:
          type: string
          minLength: 8
    
    UserResponse:
      type: object
      properties:
        id:
          type: integer
        username:
          type: string
        email:
          type: string
        created_at:
          type: string
          format: date-time
```

---

# Caching Strategies

## HTTP Caching

### Cache-Control Headers

```
Cache-Control: public, max-age=300
├─ public: Cacheable by any cache
├─ private: Only client-side cache
├─ max-age=300: Cache valid for 300 seconds

Cache-Control: no-cache
├─ Must revalidate with server
├─ Can use if revalidation succeeds

Cache-Control: no-store
├─ Never cache (sensitive data)

Cache-Control: must-revalidate
├─ After expiry, must revalidate
├─ Can't use stale response

Example responses:
// Cache for 5 minutes
GET /products
Cache-Control: public, max-age=300

// Don't cache at all
GET /user/profile
Cache-Control: no-store

// Cache but revalidate
GET /posts
Cache-Control: private, must-revalidate, max-age=60
```

### ETag & Last-Modified

```
Server sends:
GET /users/123
HTTP/1.1 200 OK
ETag: "33a64df551425fcc55e4d42a148795d9f25f89d4"
Last-Modified: Wed, 05 Nov 2024 13:30:00 GMT

Client caches response

Later request:
GET /users/123
If-None-Match: "33a64df551425fcc55e4d42a148795d9f25f89d4"
If-Modified-Since: Wed, 05 Nov 2024 13:30:00 GMT

Server responds:
HTTP/1.1 304 Not Modified
(No body, client uses cached version)
```

## Application-Level Caching

```java
@RestController
@RequestMapping("/api/v1/products")
public class ProductsController {
    @Autowired
    private ProductService productService;
    
    @Autowired
    private CacheManager cacheManager;
    
    // Cache product for 1 hour
    @GetMapping("/{id}")
    @Cacheable(value = "products", key = "#id")
    public ResponseEntity<ProductResponse> getProduct(@PathVariable Long id) {
        Product product = productService.getProduct(id);
        return ResponseEntity.ok(ProductResponse.from(product));
    }
    
    // Update invalidates cache
    @PutMapping("/{id}")
    @CacheEvict(value = "products", key = "#id")
    public ResponseEntity<ProductResponse> updateProduct(
            @PathVariable Long id,
            @RequestBody UpdateProductRequest request) {
        Product updated = productService.updateProduct(id, request);
        return ResponseEntity.ok(ProductResponse.from(updated));
    }
    
    // Manually manage cache
    @PostMapping("{id}/clear-cache")
    public ResponseEntity<Void> clearProductCache(@PathVariable Long id) {
        Cache cache = cacheManager.getCache("products");
        cache.evict(id);
        return ResponseEntity.noContent().build();
    }
}

@Configuration
@EnableCaching
public class CacheConfig {
    @Bean
    public CacheManager cacheManager() {
        SimpleCacheManager cacheManager = new SimpleCacheManager();
        cacheManager.setCaches(Arrays.asList(
            new ConcurrentMapCache("products"),
            new ConcurrentMapCache("users"),
            new ConcurrentMapCache("orders")
        ));
        return cacheManager;
    }
}
```

---

# Security Best Practices

## HTTPS/TLS

```
All API communication must use HTTPS

Certificate configuration:
server:
  ssl:
    key-store: classpath:keystore.jks
    key-store-password: ${KEYSTORE_PASSWORD}
    key-store-type: JKS
    key-alias: tomcat

HTTP Strict Transport Security (HSTS):
response.setHeader("Strict-Transport-Security", 
                   "max-age=31536000; includeSubDomains; preload");

Force HTTPS redirect:
@Configuration
public class SecurityConfig {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http.requiresChannel()
            .anyRequest()
            .requiresSecure();
        return http.build();
    }
}
```

## Input Validation & Sanitization

```java
@RestController
@RequestMapping("/api/users")
public class UsersController {
    
    @PostMapping
    public ResponseEntity<?> createUser(
            @Valid @RequestBody CreateUserRequest request) {
        // @Valid triggers validation using Bean Validation
        return ResponseEntity.status(201).body(userService.createUser(request));
    }
}

@Data
public class CreateUserRequest {
    
    @NotBlank(message = "Username is required")
    @Size(min = 3, max = 50, message = "Username must be 3-50 characters")
    @Pattern(regexp = "^[a-zA-Z0-9_-]*$", message = "Username contains invalid characters")
    private String username;
    
    @NotBlank(message = "Email is required")
    @Email(message = "Email must be valid")
    private String email;
    
    @NotBlank(message = "Password is required")
    @Size(min = 8, message = "Password must be at least 8 characters")
    @Pattern(
        regexp = "^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d)(?=.*[@$!%*?&])[A-Za-z\\d@$!%*?&]*$",
        message = "Password must contain uppercase, lowercase, digit, and special character"
    )
    private String password;
}

// Sanitize output to prevent XSS
@RestController
public class PostsController {
    
    @GetMapping("/posts/{id}")
    public ResponseEntity<PostResponse> getPost(@PathVariable Long id) {
        Post post = postService.getPost(id);
        
        // Sanitize HTML content
        String sanitizedContent = sanitizeHtml(post.getContent());
        
        return ResponseEntity.ok(new PostResponse(
            post.getId(),
            sanitizedContent,
            post.getAuthor()
        ));
    }
    
    private String sanitizeHtml(String html) {
        // Use library like jsoup or OWASP ESAPI
        return Jsoup.clean(html, Whitelist.basicWithImages());
    }
}
```

## CORS (Cross-Origin Resource Sharing)

```java
@Configuration
public class CorsConfig {
    @Bean
    public WebMvcConfigurer corsConfigurer() {
        return new WebMvcConfigurer() {
            @Override
            public void addCorsMappings(CorsRegistry registry) {
                registry.addMapping("/api/**")
                    .allowedOrigins("https://example.com", "https://app.example.com")
                    .allowedMethods("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS")
                    .allowedHeaders("*")
                    .allowCredentials(true)
                    .maxAge(3600);  // Cache preflight for 1 hour
                
                // Don't expose all endpoints to all origins
                registry.addMapping("/api/admin/**")
                    .allowedOrigins("https://admin.example.com")
                    .allowedMethods("*")
                    .maxAge(3600);
            }
        };
    }
}

// Response includes CORS headers
Access-Control-Allow-Origin: https://example.com
Access-Control-Allow-Methods: GET, POST, PUT, PATCH, DELETE, OPTIONS
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Allow-Credentials: true
Access-Control-Max-Age: 3600
```

## SQL Injection Prevention

```java
// ❌ VULNERABLE
public User findByUsername(String username) {
    String query = "SELECT * FROM users WHERE username = '" + username + "'";
    // If username = "' OR '1'='1", becomes: SELECT * FROM users WHERE username = '' OR '1'='1'
}

// ✅ SAFE - Use parameterized queries
@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    @Query("SELECT u FROM User u WHERE u.username = :username")
    Optional<User> findByUsername(@Param("username") String username);
}

// ✅ SAFE - Spring Data with derived queries
User findByUsername(String username);
```

## Password Security

```java
@Configuration
public class SecurityConfig {
    @Bean
    public PasswordEncoder passwordEncoder() {
        // Use bcrypt with strength 12 (slow = secure)
        return new BCryptPasswordEncoder(12);
    }
}

@Service
public class UserService {
    @Autowired
    private PasswordEncoder passwordEncoder;
    
    public User createUser(String username, String plainPassword) {
        // Hash password before storing
        String hashedPassword = passwordEncoder.encode(plainPassword);
        
        User user = new User();
        user.setUsername(username);
        user.setPasswordHash(hashedPassword);
        
        return userRepository.save(user);
    }
    
    public boolean authenticate(String username, String providedPassword) {
        User user = userRepository.findByUsername(username).orElse(null);
        if (user == null) return false;
        
        // Compare provided password with stored hash
        return passwordEncoder.matches(providedPassword, user.getPasswordHash());
    }
}
```

---

## Quick Reference - API Design Checklist

### Endpoint Design
✅ Use nouns for resources (/users, /posts, not /getUsers)  
✅ Use HTTP methods for operations (GET, POST, PUT, PATCH, DELETE)  
✅ Use consistent naming (plural resources)  
✅ Support filtering, sorting, pagination on collections  
✅ Return appropriate HTTP status codes  
✅ Use nested resources for hierarchies  

### Request/Response
✅ Accept JSON (Content-Type: application/json)  
✅ Return JSON responses  
✅ Include pagination metadata  
✅ Standardize error responses  
✅ Use consistent date/time format (ISO 8601)  
✅ Include request ID for tracing  

### Security
✅ Require HTTPS for all endpoints  
✅ Validate all input  
✅ Use strong authentication (JWT/OAuth2)  
✅ Implement authorization checks  
✅ Rate limit API calls  
✅ Hash passwords with bcrypt  
✅ Prevent SQL injection (parameterized queries)  
✅ Handle CORS properly  
✅ Log security events  

### Performance
✅ Implement caching (HTTP + application level)  
✅ Create appropriate indexes  
✅ Paginate large result sets  
✅ Use compression (gzip)  
✅ Return only needed fields  
✅ Monitor API performance  

### Documentation
✅ Document all endpoints with Swagger/OpenAPI  
✅ Include request/response examples  
✅ Document error codes  
✅ Provide code examples in SDKs  
✅ Keep documentation updated  

### Versioning
✅ Plan for API versions early  
✅ Provide deprecation notices  
✅ Support old versions during transition  
✅ Document breaking changes  

---

## Summary

| Topic | Key Points |
|-------|-----------|
| **REST** | Resource-oriented, stateless, use HTTP methods |
| **Methods** | GET (read), POST (create), PUT/PATCH (update), DELETE (delete) |
| **Status Codes** | 2xx success, 3xx redirect, 4xx client error, 5xx server error |
| **Resources** | Nouns, plural, hierarchical when appropriate |
| **Versioning** | URL path most common, provide migration path |
| **Auth** | JWT/OAuth2 modern, API key for simple, session for traditional |
| **Error Handling** | Standardized format, include code, message, details |
| **Caching** | HTTP headers + application-level, use ETags |
| **Rate Limiting** | Token bucket or sliding window, include headers |
| **Security** | HTTPS, input validation, SQL injection prevention, CORS |
| **Documentation** | OpenAPI/Swagger, keep updated |

REST APIs done right are secure, scalable, and maintainable! 🚀
