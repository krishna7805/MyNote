# REST API Design - Practical Examples & Real-World Scenarios
## Complete Working Implementations with Spring Boot

---

## Table of Contents
1. [E-Commerce API](#e-commerce-api)
2. [Social Media API](#social-media-api)
3. [Blog Platform API](#blog-platform-api)
4. [Advanced Query Patterns](#advanced-query-patterns)
5. [Error Handling Implementation](#error-handling-implementation)
6. [Authentication & Authorization](#authentication--authorization)
7. [Caching & Performance](#caching--performance)
8. [API Testing](#api-testing)
9. [Real-World Problems & Solutions](#real-world-problems--solutions)

---

# E-Commerce API

## Complete Working Implementation

### 1. Models & Entities

```java
// Product Entity
@Data
@Entity
@Table(name = "products")
public class Product {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @NotBlank
    private String name;
    
    @NotBlank
    private String description;
    
    @ManyToOne
    @JoinColumn(name = "category_id")
    private Category category;
    
    @NotNull
    @DecimalMin("0.01")
    private BigDecimal price;
    
    @DecimalMin("0")
    private BigDecimal cost;
    
    private Integer stockQuantity;
    
    private String sku;
    
    private Boolean isActive = true;
    
    @CreationTimestamp
    private LocalDateTime createdAt;
    
    @UpdateTimestamp
    private LocalDateTime updatedAt;
}

// Order Entity
@Data
@Entity
@Table(name = "orders")
public class Order {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @ManyToOne
    @JoinColumn(name = "user_id")
    private User user;
    
    @Column(unique = true)
    private String orderNumber;
    
    @Enumerated(EnumType.STRING)
    private OrderStatus status = OrderStatus.PENDING;
    
    @NotNull
    private BigDecimal subtotal;
    
    private BigDecimal taxAmount = BigDecimal.ZERO;
    
    private BigDecimal shippingCost = BigDecimal.ZERO;
    
    private BigDecimal discountAmount = BigDecimal.ZERO;
    
    @NotNull
    private BigDecimal totalAmount;
    
    @OneToMany(cascade = CascadeType.ALL, mappedBy = "order")
    private List<OrderItem> items = new ArrayList<>();
    
    @CreationTimestamp
    private LocalDateTime createdAt;
    
    @UpdateTimestamp
    private LocalDateTime updatedAt;
}

// Order Item Entity
@Data
@Entity
@Table(name = "order_items")
public class OrderItem {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @ManyToOne
    @JoinColumn(name = "order_id")
    private Order order;
    
    @ManyToOne
    @JoinColumn(name = "product_id")
    private Product product;
    
    @NotNull
    private Integer quantity;
    
    @NotNull
    private BigDecimal unitPrice;
    
    private BigDecimal discountPercent = BigDecimal.ZERO;
    
    @NotNull
    private BigDecimal lineTotal;
}

// DTOs
@Data
public class ProductResponse {
    private Long id;
    private String name;
    private String description;
    private String category;
    private BigDecimal price;
    private Integer stockQuantity;
    private Boolean isActive;
    private LocalDateTime createdAt;
    
    public static ProductResponse from(Product product) {
        ProductResponse response = new ProductResponse();
        response.setId(product.getId());
        response.setName(product.getName());
        response.setDescription(product.getDescription());
        response.setCategory(product.getCategory().getName());
        response.setPrice(product.getPrice());
        response.setStockQuantity(product.getStockQuantity());
        response.setIsActive(product.getIsActive());
        response.setCreatedAt(product.getCreatedAt());
        return response;
    }
}

@Data
public class OrderResponse {
    private Long id;
    private String orderNumber;
    private String status;
    private BigDecimal totalAmount;
    private List<OrderItemResponse> items;
    private LocalDateTime createdAt;
}

@Data
public class CreateOrderRequest {
    @NotEmpty(message = "Items required")
    private List<OrderItemRequest> items;
    
    private BigDecimal discountAmount = BigDecimal.ZERO;
    
    private String couponCode;
}

@Data
public class OrderItemRequest {
    @NotNull
    private Long productId;
    
    @NotNull
    @Min(1)
    private Integer quantity;
}
```

### 2. Repository Layer

```java
public interface ProductRepository extends JpaRepository<Product, Long> {
    List<Product> findByCategory(Category category);
    List<Product> findByCategoryAndIsActiveTrue(Category category);
    List<Product> findByNameContainingIgnoreCase(String name);
    Optional<Product> findBySku(String sku);
}

public interface OrderRepository extends JpaRepository<Order, Long> {
    Optional<Order> findByOrderNumber(String orderNumber);
    Page<Order> findByUser(User user, Pageable pageable);
    Page<Order> findByStatus(OrderStatus status, Pageable pageable);
    Page<Order> findByCreatedAtBetween(LocalDateTime start, LocalDateTime end, Pageable pageable);
}

public interface OrderItemRepository extends JpaRepository<OrderItem, Long> {
    List<OrderItem> findByOrder(Order order);
}
```

### 3. Service Layer

```java
@Service
@Slf4j
@Transactional
public class ProductService {
    @Autowired
    private ProductRepository productRepository;
    
    @Autowired
    private CategoryRepository categoryRepository;
    
    // Get product with caching
    @Cacheable(value = "products", key = "#id")
    public Product getProduct(Long id) {
        return productRepository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Product not found"));
    }
    
    // List products with pagination and filtering
    public Page<Product> listProducts(
            Long categoryId,
            String search,
            BigDecimal minPrice,
            BigDecimal maxPrice,
            String sortBy,
            Pageable pageable) {
        
        return productRepository.findAll((root, query, cb) -> {
            List<Predicate> predicates = new ArrayList<>();
            
            if (categoryId != null) {
                predicates.add(cb.equal(root.get("category").get("id"), categoryId));
            }
            
            if (search != null && !search.isEmpty()) {
                predicates.add(cb.like(cb.lower(root.get("name")), 
                    "%" + search.toLowerCase() + "%"));
            }
            
            if (minPrice != null) {
                predicates.add(cb.ge(root.get("price"), minPrice));
            }
            
            if (maxPrice != null) {
                predicates.add(cb.le(root.get("price"), maxPrice));
            }
            
            predicates.add(cb.equal(root.get("isActive"), true));
            
            return cb.and(predicates.toArray(new Predicate[0]));
        }, pageable);
    }
    
    // Create product
    public Product createProduct(CreateProductRequest request) {
        // Check duplicate SKU
        if (request.getSku() != null && 
            productRepository.findBySku(request.getSku()).isPresent()) {
            throw new DuplicateResourceException("SKU already exists");
        }
        
        Category category = categoryRepository.findById(request.getCategoryId())
            .orElseThrow(() -> new ResourceNotFoundException("Category not found"));
        
        Product product = new Product();
        product.setName(request.getName());
        product.setDescription(request.getDescription());
        product.setCategory(category);
        product.setPrice(request.getPrice());
        product.setCost(request.getCost());
        product.setStockQuantity(request.getStockQuantity());
        product.setSku(request.getSku());
        
        log.info("Creating product: {}", request.getName());
        return productRepository.save(product);
    }
    
    // Update product and invalidate cache
    @CacheEvict(value = "products", key = "#id")
    public Product updateProduct(Long id, UpdateProductRequest request) {
        Product product = getProduct(id);
        
        if (request.getName() != null) {
            product.setName(request.getName());
        }
        if (request.getPrice() != null) {
            product.setPrice(request.getPrice());
        }
        if (request.getStockQuantity() != null) {
            product.setStockQuantity(request.getStockQuantity());
        }
        
        log.info("Updating product: {}", id);
        return productRepository.save(product);
    }
    
    // Delete product
    @CacheEvict(value = "products", key = "#id")
    public void deleteProduct(Long id) {
        Product product = getProduct(id);
        product.setIsActive(false);
        productRepository.save(product);
        log.info("Deleted product: {}", id);
    }
}

@Service
@Slf4j
@Transactional
public class OrderService {
    @Autowired
    private OrderRepository orderRepository;
    
    @Autowired
    private OrderItemRepository orderItemRepository;
    
    @Autowired
    private ProductService productService;
    
    @Autowired
    private CouponService couponService;
    
    // Get order with authorization
    public Order getOrder(Long id, User currentUser) {
        Order order = orderRepository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Order not found"));
        
        // Only user or admin can view order
        if (!order.getUser().getId().equals(currentUser.getId()) && 
            !currentUser.isAdmin()) {
            throw new ForbiddenException("You don't have permission to view this order");
        }
        
        return order;
    }
    
    // List user's orders with pagination
    public Page<Order> getUserOrders(User user, Pageable pageable) {
        return orderRepository.findByUser(user, pageable);
    }
    
    // Create order with transaction
    public Order createOrder(CreateOrderRequest request, User user) {
        if (request.getItems().isEmpty()) {
            throw new ValidationException("Order must have at least one item");
        }
        
        // Calculate totals
        BigDecimal subtotal = BigDecimal.ZERO;
        List<OrderItem> items = new ArrayList<>();
        
        for (OrderItemRequest itemRequest : request.getItems()) {
            Product product = productService.getProduct(itemRequest.getProductId());
            
            // Check stock
            if (product.getStockQuantity() < itemRequest.getQuantity()) {
                throw new ValidationException(
                    "Insufficient stock for product: " + product.getName());
            }
            
            // Create order item
            OrderItem item = new OrderItem();
            item.setProduct(product);
            item.setQuantity(itemRequest.getQuantity());
            item.setUnitPrice(product.getPrice());
            item.setLineTotal(product.getPrice()
                .multiply(new BigDecimal(itemRequest.getQuantity())));
            
            items.add(item);
            subtotal = subtotal.add(item.getLineTotal());
        }
        
        // Apply coupon if provided
        BigDecimal discount = BigDecimal.ZERO;
        if (request.getCouponCode() != null) {
            Coupon coupon = couponService.validateCoupon(request.getCouponCode());
            discount = couponService.calculateDiscount(coupon, subtotal);
        }
        
        // Calculate tax and shipping
        BigDecimal tax = subtotal.multiply(new BigDecimal("0.1"));
        BigDecimal shipping = subtotal.compareTo(new BigDecimal(100)) > 0 ? 
            BigDecimal.ZERO : new BigDecimal("10");
        
        // Create order
        Order order = new Order();
        order.setOrderNumber(generateOrderNumber());
        order.setUser(user);
        order.setSubtotal(subtotal);
        order.setTaxAmount(tax);
        order.setShippingCost(shipping);
        order.setDiscountAmount(discount);
        order.setTotalAmount(subtotal.add(tax).add(shipping).subtract(discount));
        order.setItems(items);
        
        // Save order and items
        Order savedOrder = orderRepository.save(order);
        items.forEach(item -> item.setOrder(savedOrder));
        orderItemRepository.saveAll(items);
        
        // Deduct stock
        for (OrderItem item : items) {
            Product product = item.getProduct();
            product.setStockQuantity(product.getStockQuantity() - item.getQuantity());
        }
        
        log.info("Created order: {} for user: {}", savedOrder.getOrderNumber(), user.getId());
        return savedOrder;
    }
    
    // Cancel order
    public Order cancelOrder(Long id, User user) {
        Order order = getOrder(id, user);
        
        if (!order.getStatus().equals(OrderStatus.PENDING)) {
            throw new ValidationException("Only pending orders can be cancelled");
        }
        
        order.setStatus(OrderStatus.CANCELLED);
        
        // Restore stock
        for (OrderItem item : order.getItems()) {
            Product product = item.getProduct();
            product.setStockQuantity(product.getStockQuantity() + item.getQuantity());
        }
        
        log.info("Cancelled order: {}", id);
        return orderRepository.save(order);
    }
    
    private String generateOrderNumber() {
        return "ORD-" + System.currentTimeMillis();
    }
}
```

### 4. Controller Layer

```java
@RestController
@RequestMapping("/api/v1/products")
@Slf4j
public class ProductController {
    @Autowired
    private ProductService productService;
    
    @GetMapping
    @ApiOperation("List all products with filtering and pagination")
    public ResponseEntity<Page<ProductResponse>> listProducts(
            @RequestParam(required = false) Long categoryId,
            @RequestParam(required = false) String search,
            @RequestParam(required = false) BigDecimal minPrice,
            @RequestParam(required = false) BigDecimal maxPrice,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size,
            @RequestParam(defaultValue = "id") String sortBy) {
        
        Pageable pageable = PageRequest.of(page, size, Sort.by(sortBy));
        Page<Product> products = productService.listProducts(
            categoryId, search, minPrice, maxPrice, sortBy, pageable);
        
        return ResponseEntity.ok(
            products.map(ProductResponse::from)
        );
    }
    
    @GetMapping("/{id}")
    @ApiOperation("Get product by ID")
    @ApiResponses({
        @ApiResponse(code = 200, message = "Product found"),
        @ApiResponse(code = 404, message = "Product not found")
    })
    public ResponseEntity<ProductResponse> getProduct(@PathVariable Long id) {
        Product product = productService.getProduct(id);
        return ResponseEntity.ok(ProductResponse.from(product));
    }
    
    @PostMapping
    @ApiOperation("Create new product")
    @PreAuthorize("hasRole('ADMIN')")
    public ResponseEntity<ProductResponse> createProduct(
            @Valid @RequestBody CreateProductRequest request) {
        
        Product product = productService.createProduct(request);
        return ResponseEntity.status(201).body(ProductResponse.from(product));
    }
    
    @PutMapping("/{id}")
    @ApiOperation("Update product")
    @PreAuthorize("hasRole('ADMIN')")
    public ResponseEntity<ProductResponse> updateProduct(
            @PathVariable Long id,
            @Valid @RequestBody UpdateProductRequest request) {
        
        Product product = productService.updateProduct(id, request);
        return ResponseEntity.ok(ProductResponse.from(product));
    }
    
    @DeleteMapping("/{id}")
    @ApiOperation("Delete product")
    @PreAuthorize("hasRole('ADMIN')")
    public ResponseEntity<Void> deleteProduct(@PathVariable Long id) {
        productService.deleteProduct(id);
        return ResponseEntity.noContent().build();
    }
}

@RestController
@RequestMapping("/api/v1/orders")
@Slf4j
public class OrderController {
    @Autowired
    private OrderService orderService;
    
    @GetMapping
    @ApiOperation("Get current user's orders")
    @PreAuthorize("isAuthenticated()")
    public ResponseEntity<Page<OrderResponse>> getMyOrders(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size) {
        
        User currentUser = getCurrentUser();
        Pageable pageable = PageRequest.of(page, size, Sort.by("createdAt").descending());
        Page<Order> orders = orderService.getUserOrders(currentUser, pageable);
        
        return ResponseEntity.ok(
            orders.map(order -> {
                OrderResponse response = new OrderResponse();
                response.setId(order.getId());
                response.setOrderNumber(order.getOrderNumber());
                response.setStatus(order.getStatus().toString());
                response.setTotalAmount(order.getTotalAmount());
                response.setCreatedAt(order.getCreatedAt());
                return response;
            })
        );
    }
    
    @GetMapping("/{id}")
    @ApiOperation("Get order details")
    @PreAuthorize("isAuthenticated()")
    public ResponseEntity<OrderResponse> getOrder(@PathVariable Long id) {
        User currentUser = getCurrentUser();
        Order order = orderService.getOrder(id, currentUser);
        return ResponseEntity.ok(mapToResponse(order));
    }
    
    @PostMapping
    @ApiOperation("Create new order")
    @PreAuthorize("isAuthenticated()")
    public ResponseEntity<OrderResponse> createOrder(
            @Valid @RequestBody CreateOrderRequest request) {
        
        User currentUser = getCurrentUser();
        Order order = orderService.createOrder(request, currentUser);
        
        return ResponseEntity.status(201)
            .header("Location", "/api/v1/orders/" + order.getId())
            .body(mapToResponse(order));
    }
    
    @PostMapping("/{id}/cancel")
    @ApiOperation("Cancel order")
    @PreAuthorize("isAuthenticated()")
    public ResponseEntity<OrderResponse> cancelOrder(@PathVariable Long id) {
        User currentUser = getCurrentUser();
        Order order = orderService.cancelOrder(id, currentUser);
        return ResponseEntity.ok(mapToResponse(order));
    }
    
    private User getCurrentUser() {
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        return (User) auth.getPrincipal();
    }
    
    private OrderResponse mapToResponse(Order order) {
        // Convert to response DTO
        return new OrderResponse();
    }
}
```

---

# Social Media API

## Complete Implementation

```java
// Post Entity
@Data
@Entity
public class Post {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @ManyToOne
    @JoinColumn(name = "user_id")
    private User user;
    
    @NotBlank
    private String content;
    
    @Enumerated(EnumType.STRING)
    private PostType postType = PostType.TEXT;
    
    private Long parentPostId;
    
    private Boolean isPublished = true;
    
    private Integer likeCount = 0;
    private Integer commentCount = 0;
    private Integer repostCount = 0;
    
    @CreationTimestamp
    private LocalDateTime createdAt;
    
    @UpdateTimestamp
    private LocalDateTime updatedAt;
    
    private LocalDateTime deletedAt;
}

// Service Layer
@Service
@Slf4j
@Transactional
public class PostService {
    @Autowired
    private PostRepository postRepository;
    
    @Autowired
    private LikeRepository likeRepository;
    
    @Autowired
    private CommentRepository commentRepository;
    
    // Get user's feed (posts from followed users)
    public Page<PostResponse> getUserFeed(User user, Pageable pageable) {
        return postRepository.findFeed(user.getId(), pageable)
            .map(post -> mapToResponse(post, user));
    }
    
    // Get trending posts
    public Page<PostResponse> getTrendingPosts(Pageable pageable) {
        return postRepository.findTrending(pageable)
            .map(post -> mapToResponse(post, null));
    }
    
    // Create post
    public Post createPost(CreatePostRequest request, User user) {
        Post post = new Post();
        post.setUser(user);
        post.setContent(request.getContent());
        post.setPostType(request.getPostType());
        
        log.info("User {} created post", user.getId());
        return postRepository.save(post);
    }
    
    // Like post
    public Post likePost(Long postId, User user) {
        Post post = postRepository.findById(postId)
            .orElseThrow(() -> new ResourceNotFoundException("Post not found"));
        
        Like like = new Like();
        like.setUser(user);
        like.setPost(post);
        
        try {
            likeRepository.save(like);
            post.setLikeCount(post.getLikeCount() + 1);
            postRepository.save(post);
            log.info("User {} liked post {}", user.getId(), postId);
        } catch (DataIntegrityViolationException e) {
            throw new ValidationException("Already liked this post");
        }
        
        return post;
    }
    
    // Unlike post
    public Post unlikePost(Long postId, User user) {
        Post post = postRepository.findById(postId)
            .orElseThrow(() -> new ResourceNotFoundException("Post not found"));
        
        likeRepository.deleteByPostIdAndUserId(postId, user.getId());
        post.setLikeCount(Math.max(0, post.getLikeCount() - 1));
        postRepository.save(post);
        
        log.info("User {} unliked post {}", user.getId(), postId);
        return post;
    }
    
    // Add comment
    public Comment addComment(Long postId, CreateCommentRequest request, User user) {
        Post post = postRepository.findById(postId)
            .orElseThrow(() -> new ResourceNotFoundException("Post not found"));
        
        Comment comment = new Comment();
        comment.setPost(post);
        comment.setUser(user);
        comment.setContent(request.getContent());
        
        Comment saved = commentRepository.save(comment);
        post.setCommentCount(post.getCommentCount() + 1);
        postRepository.save(post);
        
        log.info("User {} commented on post {}", user.getId(), postId);
        return saved;
    }
    
    private PostResponse mapToResponse(Post post, User currentUser) {
        PostResponse response = new PostResponse();
        response.setId(post.getId());
        response.setContent(post.getContent());
        response.setUser(new UserSummaryResponse(post.getUser()));
        response.setLikeCount(post.getLikeCount());
        response.setCommentCount(post.getCommentCount());
        response.setCreatedAt(post.getCreatedAt());
        
        if (currentUser != null) {
            response.setUserLiked(likeRepository.existsByPostIdAndUserId(
                post.getId(), currentUser.getId()));
        }
        
        return response;
    }
}

// Controller
@RestController
@RequestMapping("/api/v1/posts")
@Slf4j
public class PostController {
    @Autowired
    private PostService postService;
    
    @GetMapping("/feed")
    @PreAuthorize("isAuthenticated()")
    public ResponseEntity<Page<PostResponse>> getFeed(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size) {
        
        User currentUser = getCurrentUser();
        Pageable pageable = PageRequest.of(page, size, Sort.by("createdAt").descending());
        
        return ResponseEntity.ok(postService.getUserFeed(currentUser, pageable));
    }
    
    @GetMapping("/trending")
    public ResponseEntity<Page<PostResponse>> getTrendingPosts(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size) {
        
        Pageable pageable = PageRequest.of(page, size, Sort.by("likeCount").descending());
        return ResponseEntity.ok(postService.getTrendingPosts(pageable));
    }
    
    @PostMapping
    @PreAuthorize("isAuthenticated()")
    public ResponseEntity<PostResponse> createPost(
            @Valid @RequestBody CreatePostRequest request) {
        
        User currentUser = getCurrentUser();
        Post post = postService.createPost(request, currentUser);
        
        return ResponseEntity.status(201).body(mapToResponse(post, currentUser));
    }
    
    @PostMapping("/{id}/like")
    @PreAuthorize("isAuthenticated()")
    public ResponseEntity<PostResponse> likePost(@PathVariable Long id) {
        User currentUser = getCurrentUser();
        Post post = postService.likePost(id, currentUser);
        return ResponseEntity.ok(mapToResponse(post, currentUser));
    }
    
    @DeleteMapping("/{id}/like")
    @PreAuthorize("isAuthenticated()")
    public ResponseEntity<PostResponse> unlikePost(@PathVariable Long id) {
        User currentUser = getCurrentUser();
        Post post = postService.unlikePost(id, currentUser);
        return ResponseEntity.ok(mapToResponse(post, currentUser));
    }
    
    @PostMapping("/{id}/comments")
    @PreAuthorize("isAuthenticated()")
    public ResponseEntity<CommentResponse> addComment(
            @PathVariable Long id,
            @Valid @RequestBody CreateCommentRequest request) {
        
        User currentUser = getCurrentUser();
        Comment comment = postService.addComment(id, request, currentUser);
        
        return ResponseEntity.status(201)
            .header("Location", "/api/v1/posts/" + id + "/comments/" + comment.getId())
            .body(mapCommentToResponse(comment));
    }
}
```

---

# Blog Platform API

```java
// Article Entity
@Data
@Entity
public class Article {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @NotBlank
    @Column(unique = true)
    private String slug;
    
    @NotBlank
    private String title;
    
    @NotBlank
    private String content;
    
    private String excerpt;
    
    @ManyToOne
    private User author;
    
    @Enumerated(EnumType.STRING)
    private ArticleStatus status = ArticleStatus.DRAFT;
    
    @ElementCollection
    private Set<String> tags = new HashSet<>();
    
    private Integer viewCount = 0;
    private Integer likeCount = 0;
    private Integer commentCount = 0;
    
    @CreationTimestamp
    private LocalDateTime createdAt;
    
    @UpdateTimestamp
    private LocalDateTime updatedAt;
    
    private LocalDateTime publishedAt;
}

// Service
@Service
@Slf4j
@Transactional
public class ArticleService {
    @Autowired
    private ArticleRepository articleRepository;
    
    // Get published articles with pagination
    public Page<ArticleResponse> getPublishedArticles(Pageable pageable) {
        return articleRepository.findByStatusAndPublishedAtNotNull(
            ArticleStatus.PUBLISHED, pageable)
            .map(this::mapToResponse);
    }
    
    // Search articles
    public Page<ArticleResponse> searchArticles(
            String keyword,
            Set<String> tags,
            LocalDateTime startDate,
            LocalDateTime endDate,
            Pageable pageable) {
        
        return articleRepository.findAll((root, query, cb) -> {
            List<Predicate> predicates = new ArrayList<>();
            
            predicates.add(cb.equal(root.get("status"), ArticleStatus.PUBLISHED));
            
            if (keyword != null && !keyword.isEmpty()) {
                predicates.add(cb.or(
                    cb.like(cb.lower(root.get("title")), 
                        "%" + keyword.toLowerCase() + "%"),
                    cb.like(cb.lower(root.get("content")), 
                        "%" + keyword.toLowerCase() + "%")
                ));
            }
            
            if (tags != null && !tags.isEmpty()) {
                predicates.add(root.get("tags").in(tags));
            }
            
            if (startDate != null) {
                predicates.add(cb.ge(root.get("publishedAt"), startDate));
            }
            
            if (endDate != null) {
                predicates.add(cb.le(root.get("publishedAt"), endDate));
            }
            
            return cb.and(predicates.toArray(new Predicate[0]));
        }, pageable).map(this::mapToResponse);
    }
    
    // Create article
    public Article createArticle(CreateArticleRequest request, User author) {
        // Validate unique slug
        if (articleRepository.findBySlug(request.getSlug()).isPresent()) {
            throw new DuplicateResourceException("Article slug must be unique");
        }
        
        Article article = new Article();
        article.setSlug(request.getSlug());
        article.setTitle(request.getTitle());
        article.setContent(request.getContent());
        article.setExcerpt(request.getExcerpt());
        article.setAuthor(author);
        article.setTags(request.getTags());
        
        log.info("Author {} created article: {}", author.getId(), request.getTitle());
        return articleRepository.save(article);
    }
    
    // Publish article
    public Article publishArticle(Long id, User author) {
        Article article = getArticleForEdit(id, author);
        
        if (!article.getStatus().equals(ArticleStatus.DRAFT)) {
            throw new ValidationException("Only draft articles can be published");
        }
        
        article.setStatus(ArticleStatus.PUBLISHED);
        article.setPublishedAt(LocalDateTime.now());
        
        log.info("Author {} published article: {}", author.getId(), article.getTitle());
        return articleRepository.save(article);
    }
    
    // Increment view count
    @CacheEvict(value = "article", key = "#slug")
    public void incrementViewCount(String slug) {
        Article article = articleRepository.findBySlug(slug)
            .orElseThrow(() -> new ResourceNotFoundException("Article not found"));
        
        article.setViewCount(article.getViewCount() + 1);
        articleRepository.save(article);
    }
    
    // Get article by slug
    @Cacheable(value = "article", key = "#slug")
    public Article getArticleBySlug(String slug) {
        return articleRepository.findBySlug(slug)
            .orElseThrow(() -> new ResourceNotFoundException("Article not found"));
    }
    
    private Article getArticleForEdit(Long id, User author) {
        Article article = articleRepository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Article not found"));
        
        if (!article.getAuthor().getId().equals(author.getId()) && !author.isAdmin()) {
            throw new ForbiddenException("You can only edit your own articles");
        }
        
        return article;
    }
    
    private ArticleResponse mapToResponse(Article article) {
        ArticleResponse response = new ArticleResponse();
        response.setId(article.getId());
        response.setSlug(article.getSlug());
        response.setTitle(article.getTitle());
        response.setExcerpt(article.getExcerpt());
        response.setAuthor(new UserSummaryResponse(article.getAuthor()));
        response.setTags(article.getTags());
        response.setViewCount(article.getViewCount());
        response.setLikeCount(article.getLikeCount());
        response.setPublishedAt(article.getPublishedAt());
        return response;
    }
}

// Controller
@RestController
@RequestMapping("/api/v1/articles")
@Slf4j
public class ArticleController {
    @Autowired
    private ArticleService articleService;
    
    @GetMapping
    public ResponseEntity<Page<ArticleResponse>> getArticles(
            @RequestParam(required = false) String search,
            @RequestParam(required = false) String tags,
            @RequestParam(required = false) LocalDateTime startDate,
            @RequestParam(required = false) LocalDateTime endDate,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "10") int size) {
        
        Set<String> tagSet = tags != null ? 
            Set.of(tags.split(",")) : Collections.emptySet();
        
        Pageable pageable = PageRequest.of(page, size, Sort.by("publishedAt").descending());
        
        Page<ArticleResponse> articles = articleService.searchArticles(
            search, tagSet, startDate, endDate, pageable);
        
        return ResponseEntity.ok(articles);
    }
    
    @GetMapping("/{slug}")
    public ResponseEntity<ArticleDetailResponse> getArticle(@PathVariable String slug) {
        articleService.incrementViewCount(slug);
        
        Article article = articleService.getArticleBySlug(slug);
        ArticleDetailResponse response = mapToDetailResponse(article);
        
        return ResponseEntity.ok()
            .cacheControl(CacheControl.maxAge(Duration.ofHours(1)))
            .eTag(generateETag(article))
            .body(response);
    }
    
    @PostMapping
    @PreAuthorize("hasRole('AUTHOR')")
    public ResponseEntity<ArticleResponse> createArticle(
            @Valid @RequestBody CreateArticleRequest request) {
        
        User author = getCurrentUser();
        Article article = articleService.createArticle(request, author);
        
        return ResponseEntity.status(201)
            .header("Location", "/api/v1/articles/" + article.getSlug())
            .body(mapToResponse(article));
    }
    
    @PostMapping("/{id}/publish")
    @PreAuthorize("hasRole('AUTHOR')")
    public ResponseEntity<ArticleResponse> publishArticle(@PathVariable Long id) {
        User author = getCurrentUser();
        Article article = articleService.publishArticle(id, author);
        
        return ResponseEntity.ok(mapToResponse(article));
    }
}
```

---

# Advanced Query Patterns

## Filtering, Sorting, Searching

```java
@RestController
@RequestMapping("/api/v1/advanced")
public class AdvancedQueryController {
    
    // Complex filtering with multiple criteria
    @GetMapping("/search")
    public ResponseEntity<Page<ProductResponse>> advancedSearch(
            @RequestParam(required = false) String q,
            @RequestParam(required = false) List<String> category,
            @RequestParam(required = false) BigDecimal priceMin,
            @RequestParam(required = false) BigDecimal priceMax,
            @RequestParam(required = false) List<String> tags,
            @RequestParam(required = false) Boolean inStock,
            @RequestParam(required = false) String sortBy,
            @RequestParam(defaultValue = "asc") String sortOrder,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size) {
        
        Specification<Product> spec = ProductSpecifications.search(
            q, category, priceMin, priceMax, tags, inStock);
        
        Sort.Direction direction = sortOrder.equalsIgnoreCase("desc") ? 
            Sort.Direction.DESC : Sort.Direction.ASC;
        Pageable pageable = PageRequest.of(page, size, 
            Sort.by(direction, sortBy != null ? sortBy : "id"));
        
        Page<Product> products = productRepository.findAll(spec, pageable);
        return ResponseEntity.ok(products.map(ProductResponse::from));
    }
}

// Specification class for complex queries
@Component
public class ProductSpecifications {
    
    public static Specification<Product> search(
            String q,
            List<String> categories,
            BigDecimal priceMin,
            BigDecimal priceMax,
            List<String> tags,
            Boolean inStock) {
        
        return (root, query, cb) -> {
            List<Predicate> predicates = new ArrayList<>();
            
            // Search by name or description
            if (q != null && !q.isEmpty()) {
                String searchPattern = "%" + q.toLowerCase() + "%";
                predicates.add(cb.or(
                    cb.like(cb.lower(root.get("name")), searchPattern),
                    cb.like(cb.lower(root.get("description")), searchPattern)
                ));
            }
            
            // Filter by categories
            if (categories != null && !categories.isEmpty()) {
                predicates.add(root.get("category").get("name").in(categories));
            }
            
            // Price range
            if (priceMin != null) {
                predicates.add(cb.ge(root.get("price"), priceMin));
            }
            if (priceMax != null) {
                predicates.add(cb.le(root.get("price"), priceMax));
            }
            
            // Stock filter
            if (inStock != null && inStock) {
                predicates.add(cb.gt(root.get("stockQuantity"), 0));
            }
            
            // Active products only
            predicates.add(cb.equal(root.get("isActive"), true));
            
            return cb.and(predicates.toArray(new Predicate[0]));
        };
    }
}

// Cursor-based pagination for large datasets
@Data
public class CursorResponse<T> {
    private List<T> items;
    private String nextCursor;
    private String prevCursor;
    private Boolean hasMore;
}

@Service
public class CursorPaginationService {
    
    public <T> CursorResponse<T> paginate(
            List<T> items,
            int pageSize,
            String cursor) {
        
        int startIndex = cursor != null ? Integer.parseInt(cursor) : 0;
        int endIndex = Math.min(startIndex + pageSize, items.size());
        
        List<T> pageItems = items.subList(startIndex, endIndex);
        
        CursorResponse<T> response = new CursorResponse<>();
        response.setItems(pageItems);
        response.setHasMore(endIndex < items.size());
        response.setNextCursor(response.getHasMore() ? 
            String.valueOf(endIndex) : null);
        response.setPrevCursor(startIndex > 0 ? 
            String.valueOf(Math.max(0, startIndex - pageSize)) : null);
        
        return response;
    }
}
```

---

# Error Handling Implementation

```java
// Custom exceptions
public class ApiException extends RuntimeException {
    private String code;
    private int status;
    
    public ApiException(String code, String message, int status) {
        super(message);
        this.code = code;
        this.status = status;
    }
}

public class ValidationException extends ApiException {
    public ValidationException(String message) {
        super("VALIDATION_ERROR", message, 400);
    }
}

public class ResourceNotFoundException extends ApiException {
    public ResourceNotFoundException(String message) {
        super("RESOURCE_NOT_FOUND", message, 404);
    }
}

public class ForbiddenException extends ApiException {
    public ForbiddenException(String message) {
        super("FORBIDDEN", message, 403);
    }
}

// Global exception handler
@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {
    
    @ExceptionHandler(ApiException.class)
    public ResponseEntity<ErrorResponse> handleApiException(ApiException ex) {
        ErrorResponse error = new ErrorResponse();
        error.setCode(ex.getCode());
        error.setMessage(ex.getMessage());
        error.setStatus(ex.getStatus());
        error.setTimestamp(LocalDateTime.now());
        
        log.error("API Error: {} - {}", ex.getCode(), ex.getMessage());
        
        return ResponseEntity
            .status(ex.getStatus())
            .body(error);
    }
    
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ValidationErrorResponse> handleValidationException(
            MethodArgumentNotValidException ex) {
        
        ValidationErrorResponse error = new ValidationErrorResponse();
        error.setCode("VALIDATION_ERROR");
        error.setMessage("Request validation failed");
        error.setStatus(400);
        error.setTimestamp(LocalDateTime.now());
        
        ex.getBindingResult().getFieldErrors().forEach(fieldError ->
            error.addError(new FieldError(
                fieldError.getField(),
                fieldError.getDefaultMessage(),
                fieldError.getRejectedValue()
            ))
        );
        
        log.warn("Validation error: {}", error.getErrors());
        
        return ResponseEntity.badRequest().body(error);
    }
    
    @ExceptionHandler(DataIntegrityViolationException.class)
    public ResponseEntity<ErrorResponse> handleDataIntegrityViolation(
            DataIntegrityViolationException ex) {
        
        ErrorResponse error = new ErrorResponse();
        error.setCode("CONSTRAINT_VIOLATION");
        error.setMessage("Data integrity violation");
        error.setStatus(409);
        error.setTimestamp(LocalDateTime.now());
        
        log.error("Data integrity violation", ex);
        
        return ResponseEntity.status(409).body(error);
    }
    
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGenericException(Exception ex) {
        ErrorResponse error = new ErrorResponse();
        error.setCode("INTERNAL_SERVER_ERROR");
        error.setMessage("An unexpected error occurred");
        error.setStatus(500);
        error.setTimestamp(LocalDateTime.now());
        
        log.error("Unexpected error", ex);
        
        return ResponseEntity.status(500).body(error);
    }
}
```

---

# Authentication & Authorization

```java
// JWT Configuration
@Configuration
@EnableWebSecurity
@EnableGlobalMethodSecurity(prePostEnabled = true)
public class SecurityConfig {
    
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(12);
    }
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf().disable()
            .exceptionHandling()
                .authenticationEntryPoint(new JwtAuthenticationEntryPoint())
            .and()
            .authorizeRequests()
                .antMatchers("/api/v1/auth/**").permitAll()
                .antMatchers("/api/v1/products").permitAll()
                .antMatchers("/api/v1/articles").permitAll()
                .antMatchers("/api/v1/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            .and()
            .oauth2ResourceServer()
                .jwt();
        
        http.addFilterBefore(jwtAuthenticationFilter(), UsernamePasswordAuthenticationFilter.class);
        
        return http.build();
    }
    
    @Bean
    public JwtAuthenticationFilter jwtAuthenticationFilter() {
        return new JwtAuthenticationFilter();
    }
}

// JWT Provider
@Component
@Slf4j
public class JwtProvider {
    @Value("${jwt.secret}")
    private String jwtSecret;
    
    @Value("${jwt.expiration}")
    private int jwtExpirationInMs;
    
    public String generateToken(User user) {
        Claims claims = Jwts.claims().setSubject(user.getUsername());
        claims.put("userId", user.getId());
        claims.put("email", user.getEmail());
        claims.put("roles", user.getAuthorities().stream()
            .map(auth -> auth.getAuthority())
            .collect(Collectors.toList()));
        
        Date now = new Date();
        Date expiryDate = new Date(now.getTime() + jwtExpirationInMs);
        
        String token = Jwts.builder()
            .setClaims(claims)
            .setIssuedAt(now)
            .setExpiration(expiryDate)
            .signWith(SignatureAlgorithm.HS512, jwtSecret)
            .compact();
        
        log.info("Generated JWT token for user: {}", user.getUsername());
        return token;
    }
    
    public String getUserIdFromToken(String token) {
        Claims claims = Jwts.parser()
            .setSigningKey(jwtSecret)
            .parseClaimsJws(token)
            .getBody();
        
        return claims.get("userId").toString();
    }
    
    public boolean validateToken(String token) {
        try {
            Jwts.parser().setSigningKey(jwtSecret).parseClaimsJws(token);
            return true;
        } catch (JwtException | IllegalArgumentException ex) {
            log.error("JWT validation error: {}", ex.getMessage());
            return false;
        }
    }
}

// Auth Controller
@RestController
@RequestMapping("/api/v1/auth")
@Slf4j
public class AuthController {
    
    @Autowired
    private AuthenticationManager authenticationManager;
    
    @Autowired
    private JwtProvider jwtProvider;
    
    @Autowired
    private UserService userService;
    
    @PostMapping("/login")
    public ResponseEntity<AuthResponse> login(@Valid @RequestBody LoginRequest request) {
        try {
            Authentication authentication = authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(
                    request.getUsername(),
                    request.getPassword()
                )
            );
            
            User user = (User) authentication.getPrincipal();
            String token = jwtProvider.generateToken(user);
            
            log.info("User {} logged in successfully", request.getUsername());
            
            return ResponseEntity.ok(new AuthResponse(token, user.getUsername()));
        } catch (BadCredentialsException ex) {
            throw new ValidationException("Invalid username or password");
        }
    }
    
    @PostMapping("/register")
    public ResponseEntity<UserResponse> register(@Valid @RequestBody RegisterRequest request) {
        if (userService.existsByUsername(request.getUsername())) {
            throw new ValidationException("Username already exists");
        }
        
        if (userService.existsByEmail(request.getEmail())) {
            throw new ValidationException("Email already exists");
        }
        
        User user = userService.createUser(request);
        String token = jwtProvider.generateToken(user);
        
        log.info("New user registered: {}", request.getUsername());
        
        return ResponseEntity.status(201).body(new UserResponse(user, token));
    }
}
```

---

# API Testing

```java
@SpringBootTest
@AutoConfigureMockMvc
public class ProductControllerTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @MockBean
    private ProductService productService;
    
    @Test
    public void testGetProducts_Success() throws Exception {
        // Arrange
        Product product = new Product();
        product.setId(1L);
        product.setName("Test Product");
        product.setPrice(new BigDecimal("99.99"));
        
        Page<Product> page = new PageImpl<>(List.of(product));
        given(productService.listProducts(
            any(), any(), any(), any(), any(), any()))
            .willReturn(page);
        
        // Act & Assert
        mockMvc.perform(get("/api/v1/products")
            .contentType(MediaType.APPLICATION_JSON))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.content[0].name").value("Test Product"))
            .andExpect(jsonPath("$.content[0].price").value(99.99));
    }
    
    @Test
    public void testCreateProduct_Success() throws Exception {
        // Arrange
        CreateProductRequest request = new CreateProductRequest();
        request.setName("New Product");
        request.setPrice(new BigDecimal("49.99"));
        
        Product product = new Product();
        product.setId(1L);
        product.setName("New Product");
        
        given(productService.createProduct(any())).willReturn(product);
        
        // Act & Assert
        mockMvc.perform(post("/api/v1/products")
            .contentType(MediaType.APPLICATION_JSON)
            .content(objectMapper.writeValueAsString(request))
            .header("Authorization", "Bearer " + token))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.name").value("New Product"));
    }
}
```

---

## Common REST API Patterns

### Request/Response Pattern
```
Request:  POST /api/v1/orders
Body:     { items: [...], discountCode: "SAVE10" }

Response: 201 Created
Location: /api/v1/orders/123
Body:     { id: 123, status: "pending", total: 99.99 }
```

### Webhook Notification Pattern
```
POST /webhooks/order-events
{
    "event_type": "order.created",
    "timestamp": "2024-11-05T13:30:00Z",
    "data": {
        "order_id": 123,
        "user_id": 456,
        "total": 99.99
    }
}
```

### Async Job Pattern
```
POST /api/v1/exports
{ "type": "pdf", "start_date": "2024-01-01" }

Response: 202 Accepted
{ "job_id": "uuid", "status": "processing", "check_status_url": "/api/v1/jobs/uuid" }

GET /api/v1/jobs/uuid
{ "status": "completed", "result_url": "https://..." }
```

These implementations cover real-world API development patterns and best practices! 🚀
