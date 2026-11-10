# Spring Framework Complete Guide
## Annotations, IoC, Beans & Core Concepts

---

## Table of Contents
1. [Core Concepts](#core-concepts)
2. [Inversion of Control (IoC)](#inversion-of-control)
3. [Dependency Injection](#dependency-injection)
4. [Bean Lifecycle](#bean-lifecycle)
5. [Annotations](#annotations)
6. [Configuration](#configuration)
7. [Advanced Topics](#advanced-topics)

---

## Core Concepts

### What is Spring Framework?
Spring is a lightweight, open-source Java framework that provides comprehensive infrastructure support for developing Java applications. It handles infrastructure concerns so you can focus on application logic.

**Key Principles:**
- **Non-intrusive:** Minimal impact on code
- **Modular:** Use only what you need
- **Extensible:** Build on top of it easily
- **Testable:** Promotes unit testing

---

## Inversion of Control (IoC)

### What is IoC?

Inversion of Control is a design principle where object creation and lifecycle management is handed over to a container rather than being handled manually in code.

**Traditional Approach (Without IoC):**
```java
public class UserService {
    private UserRepository repository;
    
    public UserService() {
        // Manually creating dependencies - tight coupling
        this.repository = new UserRepository();
    }
    
    public void saveUser(User user) {
        repository.save(user);
    }
}
```

**Problems:**
- Hard to test (can't mock UserRepository easily)
- Tight coupling between classes
- Difficult to swap implementations
- Manual management of object lifecycle

**With IoC (Spring):**
```java
@Component
public class UserService {
    private UserRepository repository;
    
    public UserService(UserRepository repository) {
        this.repository = repository;  // Injected by Spring
    }
    
    public void saveUser(User user) {
        repository.save(user);
    }
}

@Component
public class UserRepository {
    public void save(User user) {
        // Save logic
    }
}
```

**Benefits:**
- Loose coupling
- Easy to test and mock
- Easy to swap implementations
- Clear dependencies
- Spring manages lifecycle

### The Spring Container

The Spring Container (ApplicationContext) is responsible for:
1. Creating beans
2. Wiring dependencies
3. Managing lifecycle
4. Providing services

```java
// Creating and using the container
ApplicationContext context = new ClassPathXmlApplicationContext("beans.xml");
UserService userService = context.getBean("userService", UserService.class);
```

---

## Dependency Injection

### Types of Dependency Injection

#### 1. Constructor Injection (Recommended)
Dependencies are provided through constructor parameters.

```java
@Component
public class UserService {
    private final UserRepository repository;
    private final EmailService emailService;
    
    // Constructor injection - immutable, easy to test
    public UserService(UserRepository repository, EmailService emailService) {
        this.repository = repository;
        this.emailService = emailService;
    }
}
```

**Advantages:**
- Immutability (use `final`)
- All dependencies visible
- Easy to test
- No null checks needed

#### 2. Setter Injection
Dependencies are provided through setter methods.

```java
@Component
public class UserService {
    private UserRepository repository;
    private EmailService emailService;
    
    @Autowired
    public void setRepository(UserRepository repository) {
        this.repository = repository;
    }
    
    @Autowired
    public void setEmailService(EmailService emailService) {
        this.emailService = emailService;
    }
}
```

**Disadvantages:**
- Mutable (not thread-safe)
- Dependencies not immediately visible
- Null checks required

#### 3. Field Injection
Dependencies are injected directly into fields.

```java
@Component
public class UserService {
    @Autowired
    private UserRepository repository;
    
    @Autowired
    private EmailService emailService;
}
```

**Disadvantages:**
- Hard to test (reflection required)
- Not recommended for production
- Hidden dependencies
- Can't use final

**Recommendation:** Constructor injection is preferred.

---

## Bean Lifecycle

### What is a Bean?
A bean is an object managed by the Spring container. Spring creates, configures, and manages the lifecycle of beans.

### Bean Lifecycle Phases

```
1. Instantiation → 2. Populate Properties → 3. Set Bean Name/Factory
    ↓
4. Post-Construct Processing → 5. Initialization → 6. Post-Initialization
    ↓
BEAN READY FOR USE
    ↓
7. Destruction Callbacks
```

### Detailed Bean Lifecycle Example

```java
@Component
public class DatabaseConnection {
    private String url;
    
    // 1. Constructor (Instantiation)
    public DatabaseConnection() {
        System.out.println("1. Constructor called - Instantiation");
    }
    
    // 2. Setter (Property population)
    @Value("${db.url}")
    public void setUrl(String url) {
        this.url = url;
        System.out.println("2. Setter called - Property Population");
    }
    
    // 3. Post-construct (After Spring initializes the bean)
    @PostConstruct
    public void init() {
        System.out.println("3. @PostConstruct - Initialization Logic");
        System.out.println("Connecting to database at: " + url);
    }
    
    // 4. Bean is ready to use
    public void connect() {
        System.out.println("4. Bean in use");
    }
    
    // 5. Pre-destroy (Before Spring destroys the bean)
    @PreDestroy
    public void cleanup() {
        System.out.println("5. @PreDestroy - Cleanup Logic");
        System.out.println("Closing database connection");
    }
}
```

### BeanPostProcessor - Custom Lifecycle Processing

```java
@Component
public class CustomBeanPostProcessor implements BeanPostProcessor {
    
    // Called before initialization (after property population)
    @Override
    public Object postProcessBeforeInitialization(Object bean, String beanName) {
        System.out.println("Before Init: " + beanName);
        return bean;
    }
    
    // Called after initialization
    @Override
    public Object postProcessAfterInitialization(Object bean, String beanName) {
        System.out.println("After Init: " + beanName);
        return bean;
    }
}
```

---

## Annotations

### 1. Stereotype Annotations (Component Registration)

#### @Component
Generic annotation for any Spring component.

```java
@Component
public class LoggingService {
    public void log(String message) {
        System.out.println("LOG: " + message);
    }
}
```

#### @Service
For business logic/service layer. Semantically marks a service.

```java
@Service
public class UserService {
    @Autowired
    private UserRepository repository;
    
    public void createUser(User user) {
        // Business logic
        repository.save(user);
    }
}
```

#### @Repository
For data access layer. Includes exception translation.

```java
@Repository
public class UserRepository {
    @Autowired
    private JdbcTemplate jdbcTemplate;
    
    public User findById(Long id) {
        return jdbcTemplate.queryForObject(
            "SELECT * FROM users WHERE id = ?",
            new UserRowMapper(),
            id
        );
    }
    
    public void save(User user) {
        jdbcTemplate.update(
            "INSERT INTO users VALUES (?, ?)",
            user.getId(),
            user.getName()
        );
    }
}
```

#### @Controller
For web layer and request handling.

```java
@Controller
public class UserController {
    @Autowired
    private UserService userService;
    
    @GetMapping("/users/{id}")
    public String getUser(@PathVariable Long id, Model model) {
        User user = userService.findById(id);
        model.addAttribute("user", user);
        return "user-detail";
    }
}
```

#### @RestController
For RESTful web services (combines @Controller + @ResponseBody).

```java
@RestController
@RequestMapping("/api/users")
public class UserRestController {
    @Autowired
    private UserService userService;
    
    @GetMapping("/{id}")
    public ResponseEntity<User> getUser(@PathVariable Long id) {
        User user = userService.findById(id);
        return ResponseEntity.ok(user);
    }
    
    @PostMapping
    public ResponseEntity<User> createUser(@RequestBody User user) {
        User created = userService.save(user);
        return ResponseEntity.created(
            URI.create("/api/users/" + created.getId())
        ).body(created);
    }
}
```

### 2. Dependency Injection Annotations

#### @Autowired
Automatically wires dependencies by type.

```java
@Service
public class UserService {
    // 1. Constructor Injection
    private final UserRepository repository;
    
    @Autowired
    public UserService(UserRepository repository) {
        this.repository = repository;
    }
    
    // 2. Method Injection
    @Autowired
    public void configure(UserRepository repository) {
        this.repository = repository;
    }
}
```

**Handling Multiple Implementations:**

```java
public interface PaymentProcessor {
    void process(Payment payment);
}

@Component("creditCardProcessor")
public class CreditCardProcessor implements PaymentProcessor {
    @Override
    public void process(Payment payment) {
        System.out.println("Processing credit card payment");
    }
}

@Component("paypalProcessor")
public class PayPalProcessor implements PaymentProcessor {
    @Override
    public void process(Payment payment) {
        System.out.println("Processing PayPal payment");
    }
}

@Service
public class PaymentService {
    private PaymentProcessor processor;
    
    // Using @Qualifier to specify which implementation
    @Autowired
    public PaymentService(@Qualifier("creditCardProcessor") PaymentProcessor processor) {
        this.processor = processor;
    }
}
```

#### @Qualifier
Specifies which bean to inject when multiple candidates exist.

```java
@Service
public class OrderService {
    private final PaymentProcessor paymentProcessor;
    
    public OrderService(@Qualifier("creditCardProcessor") PaymentProcessor processor) {
        this.paymentProcessor = processor;
    }
}
```

#### @Primary
Designates a bean as the primary choice when multiple candidates exist.

```java
@Component
@Primary
public class PrimaryPaymentProcessor implements PaymentProcessor {
    @Override
    public void process(Payment payment) {
        System.out.println("Primary processor");
    }
}

@Service
public class OrderService {
    @Autowired
    private PaymentProcessor processor;  // Will inject PrimaryPaymentProcessor
}
```

### 3. Configuration Annotations

#### @Configuration
Declares a class as a source of bean definitions.

```java
@Configuration
public class AppConfig {
    
    @Bean
    public UserRepository userRepository() {
        return new UserRepository();
    }
    
    @Bean
    public UserService userService(UserRepository repository) {
        return new UserService(repository);
    }
}
```

#### @Bean
Defines a bean within a @Configuration class.

```java
@Configuration
public class DataSourceConfig {
    
    @Bean
    public DataSource dataSource() {
        return new HikariDataSource(hikariConfig());
    }
    
    @Bean
    public JdbcTemplate jdbcTemplate(DataSource dataSource) {
        return new JdbcTemplate(dataSource);
    }
}
```

#### @Scope
Defines the lifecycle scope of a bean.

```java
// Singleton - one instance per container (default)
@Component
@Scope("singleton")
public class SingletonService {
}

// Prototype - new instance each time
@Component
@Scope("prototype")
public class PrototypeService {
}

// Request - one instance per HTTP request
@Component
@Scope("request")
public class RequestService {
}

// Session - one instance per HTTP session
@Component
@Scope("session")
public class SessionService {
}
```

### 4. Property and Value Annotations

#### @Value
Injects values into fields/parameters.

```java
@Component
public class AppProperties {
    
    // From properties file
    @Value("${app.name}")
    private String appName;
    
    // From environment variable
    @Value("${SERVER_PORT:8080}")
    private int port;
    
    // Hardcoded value
    @Value("default-user")
    private String defaultUser;
    
    // List injection
    @Value("${allowed.users}")
    private List<String> allowedUsers;
}
```

#### @PropertySource
Loads external properties file.

```java
@Configuration
@PropertySource("classpath:app.properties")
public class Config {
}
```

### 5. Conditional Annotations

#### @ConditionalOnProperty
Registers bean conditionally based on property.

```java
@Component
@ConditionalOnProperty(name = "feature.analytics.enabled", havingValue = "true")
public class AnalyticsService {
    public void trackEvent(String event) {
        System.out.println("Tracking: " + event);
    }
}
```

#### @ConditionalOnClass
Registers bean if a class is on the classpath.

```java
@Component
@ConditionalOnClass(JdbcTemplate.class)
public class JdbcConfiguration {
}
```

### 6. Request Mapping Annotations (Web)

```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        // PathVariable - extracts from URL path
    }
    
    @PostMapping
    public User createUser(@RequestBody User user) {
        // RequestBody - deserializes from request body
    }
    
    @PutMapping("/{id}")
    public User updateUser(@PathVariable Long id, @RequestBody User user) {
    }
    
    @DeleteMapping("/{id}")
    public void deleteUser(@PathVariable Long id) {
    }
    
    @GetMapping("/search")
    public List<User> search(@RequestParam String name) {
        // RequestParam - extracts from query parameters
    }
    
    @PostMapping("/upload")
    public String upload(@RequestParam("file") MultipartFile file) {
        // File upload
    }
}
```

### 7. Validation Annotations

```java
@Data
public class User {
    @NotNull(message = "ID cannot be null")
    private Long id;
    
    @NotBlank(message = "Name is required")
    @Size(min = 2, max = 100)
    private String name;
    
    @Email(message = "Invalid email format")
    private String email;
    
    @Min(18)
    @Max(100)
    private Integer age;
    
    @Pattern(regexp = "^[0-9]{10}$", message = "Phone must be 10 digits")
    private String phone;
}

@RestController
public class UserController {
    @PostMapping("/users")
    public ResponseEntity<User> createUser(@Valid @RequestBody User user) {
        // @Valid triggers validation before method execution
        return ResponseEntity.ok(user);
    }
}
```

---

## Configuration

### XML Configuration (Legacy)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd">
    
    <!-- Bean definition -->
    <bean id="userRepository" class="com.example.UserRepository"/>
    
    <!-- Constructor injection -->
    <bean id="userService" class="com.example.UserService">
        <constructor-arg ref="userRepository"/>
    </bean>
    
    <!-- Setter injection -->
    <bean id="emailService" class="com.example.EmailService">
        <property name="smtpHost" value="smtp.gmail.com"/>
        <property name="smtpPort" value="587"/>
    </bean>
</beans>
```

### Java Configuration (Recommended)

```java
@Configuration
public class AppConfiguration {
    
    @Bean
    public UserRepository userRepository() {
        return new UserRepository();
    }
    
    @Bean
    public UserService userService(UserRepository repository) {
        return new UserService(repository);
    }
    
    @Bean
    public EmailService emailService() {
        EmailService service = new EmailService();
        service.setSmtpHost("smtp.gmail.com");
        service.setSmtpPort(587);
        return service;
    }
}
```

### Annotation-Based (Component Scanning)

```java
@SpringBootApplication
@ComponentScan(basePackages = {"com.example.service", "com.example.repository"})
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

---

## Advanced Topics

### 1. AOP (Aspect-Oriented Programming)

```java
@Aspect
@Component
public class LoggingAspect {
    
    // Pointcut - defines where advice should be applied
    @Pointcut("execution(* com.example.service.*.*(..))")
    public void serviceLayer() {
    }
    
    // Before advice - runs before method execution
    @Before("serviceLayer()")
    public void beforeMethod(JoinPoint joinPoint) {
        System.out.println("Before: " + joinPoint.getSignature());
    }
    
    // After advice - runs after method execution
    @After("serviceLayer()")
    public void afterMethod(JoinPoint joinPoint) {
        System.out.println("After: " + joinPoint.getSignature());
    }
    
    // Around advice - wraps entire method execution
    @Around("serviceLayer()")
    public Object aroundMethod(ProceedingJoinPoint joinPoint) throws Throwable {
        long startTime = System.currentTimeMillis();
        
        Object result = joinPoint.proceed();  // Execute actual method
        
        long endTime = System.currentTimeMillis();
        System.out.println("Execution time: " + (endTime - startTime) + "ms");
        
        return result;
    }
    
    // After throwing advice - runs if method throws exception
    @AfterThrowing(pointcut = "serviceLayer()", throwing = "exception")
    public void afterThrowing(JoinPoint joinPoint, Exception exception) {
        System.out.println("Exception in: " + joinPoint.getSignature());
        System.out.println("Exception: " + exception.getMessage());
    }
}
```

### 2. Event-Driven Architecture

```java
// Custom event
public class UserCreatedEvent extends ApplicationEvent {
    private final User user;
    
    public UserCreatedEvent(Object source, User user) {
        super(source);
        this.user = user;
    }
    
    public User getUser() {
        return user;
    }
}

// Event publisher
@Service
public class UserService {
    @Autowired
    private ApplicationEventPublisher eventPublisher;
    
    public void createUser(User user) {
        // Save user
        // Publish event
        eventPublisher.publishEvent(new UserCreatedEvent(this, user));
    }
}

// Event listener
@Component
public class UserEventListener {
    
    @EventListener
    public void onUserCreated(UserCreatedEvent event) {
        User user = event.getUser();
        System.out.println("User created: " + user.getName());
        // Send welcome email, update analytics, etc.
    }
}
```

### 3. Custom Bean Annotations

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Component
public @interface MyService {
    String value() default "";
}

// Usage
@MyService("myCustomService")
public class MyCustomService {
}
```

### 4. Profile-Based Configuration

```java
@Configuration
@Profile("development")
public class DevelopmentConfig {
    @Bean
    public DataSource dataSource() {
        return new H2DataSource();  // In-memory DB for development
    }
}

@Configuration
@Profile("production")
public class ProductionConfig {
    @Bean
    public DataSource dataSource() {
        return new ProductionDataSource();  // Real DB
    }
}

// Activate profile
@SpringBootTest(properties = "spring.profiles.active=test")
public class ApplicationTest {
}
```

### 5. Circular Dependency Resolution

```java
// Problem: Circular dependency
@Service
public class ServiceA {
    @Autowired
    private ServiceB serviceB;
}

@Service
public class ServiceB {
    @Autowired
    private ServiceA serviceA;  // Circular!
}

// Solution 1: Use setter injection or method injection
@Service
public class ServiceB {
    private ServiceA serviceA;
    
    @Autowired
    public void setServiceA(ServiceA serviceA) {
        this.serviceA = serviceA;
    }
}

// Solution 2: Use ObjectProvider (lazy loading)
@Service
public class ServiceB {
    private final ObjectProvider<ServiceA> serviceAProvider;
    
    public ServiceB(ObjectProvider<ServiceA> serviceAProvider) {
        this.serviceAProvider = serviceAProvider;
    }
    
    public void doSomething() {
        ServiceA serviceA = serviceAProvider.getIfAvailable();
    }
}
```

---

## Complete Practical Example

```java
// Entity
@Data
@Entity
@Table(name = "products")
public class Product {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @NotBlank
    private String name;
    
    @Min(0)
    private BigDecimal price;
    
    private String description;
}

// Repository
@Repository
public interface ProductRepository extends JpaRepository<Product, Long> {
    List<Product> findByNameContaining(String name);
}

// Service
@Service
@Slf4j
public class ProductService {
    private final ProductRepository repository;
    private final ApplicationEventPublisher eventPublisher;
    
    @Autowired
    public ProductService(ProductRepository repository, 
                         ApplicationEventPublisher eventPublisher) {
        this.repository = repository;
        this.eventPublisher = eventPublisher;
    }
    
    @Transactional
    public Product createProduct(Product product) {
        log.info("Creating product: {}", product.getName());
        Product saved = repository.save(product);
        eventPublisher.publishEvent(new ProductCreatedEvent(this, saved));
        return saved;
    }
    
    public Product getProduct(Long id) {
        return repository.findById(id)
            .orElseThrow(() -> new ProductNotFoundException(id));
    }
    
    public List<Product> searchProducts(String query) {
        return repository.findByNameContaining(query);
    }
}

// Controller
@RestController
@RequestMapping("/api/products")
@Slf4j
public class ProductController {
    private final ProductService productService;
    
    @Autowired
    public ProductController(ProductService productService) {
        this.productService = productService;
    }
    
    @PostMapping
    public ResponseEntity<Product> createProduct(@Valid @RequestBody Product product) {
        Product created = productService.createProduct(product);
        return ResponseEntity.created(URI.create("/api/products/" + created.getId()))
            .body(created);
    }
    
    @GetMapping("/{id}")
    public ResponseEntity<Product> getProduct(@PathVariable Long id) {
        return ResponseEntity.ok(productService.getProduct(id));
    }
    
    @GetMapping
    public ResponseEntity<List<Product>> search(@RequestParam(required = false) String q) {
        List<Product> products = q != null ? 
            productService.searchProducts(q) : 
            productService.getAllProducts();
        return ResponseEntity.ok(products);
    }
}

// Exception Handler
@RestControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(ProductNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleProductNotFound(ProductNotFoundException e) {
        return ResponseEntity.notFound().build();
    }
    
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidationError(MethodArgumentNotValidException e) {
        String message = e.getBindingResult().getAllErrors().stream()
            .map(ObjectError::getDefaultMessage)
            .collect(Collectors.joining(", "));
        
        return ResponseEntity.badRequest()
            .body(new ErrorResponse("Validation failed", message));
    }
}

// Application Entry Point
@SpringBootApplication
public class ProductManagementApp {
    public static void main(String[] args) {
        SpringApplication.run(ProductManagementApp.class, args);
    }
}
```

---

## Key Takeaways

1. **IoC Container** manages object creation and lifecycle
2. **Dependency Injection** promotes loose coupling and testability
3. **Constructor Injection** is the recommended pattern
4. **Annotations** simplify configuration and reduce boilerplate
5. **Bean Lifecycle** has distinct phases: instantiation, initialization, use, destruction
6. **@Component, @Service, @Repository, @Controller** organize code by layer
7. **@Autowired, @Qualifier, @Primary** handle dependency wiring
8. **@Configuration, @Bean** define beans programmatically
9. **AOP** enables cross-cutting concerns without code pollution
10. **Spring manages everything** - focus on business logic

---

## Best Practices

✓ Use constructor injection for mandatory dependencies  
✓ Make dependencies immutable (use `final`)  
✓ Use @Service, @Repository, @Controller for clarity  
✓ Leverage @Configuration for complex bean setup  
✓ Use profiles for environment-specific configurations  
✓ Keep AOP pointcuts specific and focused  
✓ Use @Qualifier when multiple implementations exist  
✓ Validate input with @Valid and annotations  
✓ Keep business logic out of the controller  
✓ Use Spring Data repositories instead of custom JDBC
