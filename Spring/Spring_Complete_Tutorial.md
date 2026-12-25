# Spring Framework - Complete Revision Guide
## In-Depth Coverage: Annotations, IoC, Beans, and Core Concepts

---

## Table of Contents
1. [Spring Overview](#spring-overview)
2. [Inversion of Control (IoC)](#inversion-of-control-ioc)
3. [The Application Context](#the-application-context)
4. [Beans - Foundation of Spring](#beans---foundation-of-spring)
5. [Dependency Injection (DI)](#dependency-injection-di)
6. [Spring Annotations - Complete Reference](#spring-annotations---complete-reference)
7. [Bean Configuration Methods](#bean-configuration-methods)
8. [Bean Lifecycle Management](#bean-lifecycle-management)
9. [Advanced Concepts](#advanced-concepts)
10. [Practical Examples](#practical-examples)

---

# Spring Overview

## What is Spring?

Spring is a **lightweight, non-intrusive framework** that provides comprehensive infrastructure support for developing robust Java applications. It handles the plumbing so you focus on business logic.

### Core Pillars

| Pillar | Purpose |
|--------|---------|
| **IoC Container** | Manages object lifecycle and dependencies |
| **AOP** | Cross-cutting concerns (logging, transactions, security) |
| **Data Access** | Simplified database interaction |
| **Web Framework** | MVC and RESTful web services |
| **Integration** | Enterprise integration patterns |

### Why Spring?

```
❌ Without Spring:
- Manual object creation → new UserRepository()
- Manual wiring → constructor/setter calls
- Manual lifecycle → init/destroy methods
- Tight coupling → hard to test
- Duplicate code → boilerplate everywhere

✅ With Spring:
- Automatic creation via IoC container
- Automatic wiring via DI
- Automatic lifecycle management
- Loose coupling → easy to test and mock
- Less code → focus on business logic
```

---

# Inversion of Control (IoC)

## What is IoC?

IoC is a **design principle** where the **control of object creation and lifecycle** is transferred from your code to a framework (Spring Container).

### Traditional Programming (Without IoC)

```java
// You control everything
public class Application {
    public static void main(String[] args) {
        // YOU create the dependencies
        UserRepository repo = new UserRepository();
        UserService service = new UserService(repo);
        EmailService email = new EmailService();
        service.setEmailService(email);
        
        // YOU manage lifecycle
        service.initialize();
        
        User user = new User("John", "john@example.com");
        service.save(user);
        
        // YOU cleanup
        service.destroy();
    }
}
```

**Problems:**
- ❌ Tightly coupled classes
- ❌ Hard to test (can't mock easily)
- ❌ Boilerplate code everywhere
- ❌ Difficult to swap implementations
- ❌ Manual lifecycle management

### With IoC (Spring)

```java
// Spring controls everything
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        // Spring creates and wires beans automatically
        ApplicationContext context = SpringApplication.run(Application.class, args);
        
        // Get beans from Spring container
        UserService service = context.getBean(UserService.class);
        
        User user = new User("John", "john@example.com");
        service.save(user);
        
        // Spring handles cleanup automatically
    }
}

@Service
public class UserService {
    private final UserRepository repo;
    private final EmailService email;
    
    // Spring injects dependencies automatically
    public UserService(UserRepository repo, EmailService email) {
        this.repo = repo;
        this.email = email;
    }
    
    public void save(User user) {
        repo.save(user);
        email.sendWelcomeEmail(user);
    }
}

@Repository
public class UserRepository {
    public void save(User user) {
        // Save to database
    }
}

@Component
public class EmailService {
    public void sendWelcomeEmail(User user) {
        // Send email
    }
}
```

**Benefits:**
- ✅ Loose coupling
- ✅ Easy to test with mocks
- ✅ Cleaner code
- ✅ Easy to swap implementations
- ✅ Automatic lifecycle management

---

# The Application Context

## What is ApplicationContext?

The **ApplicationContext** is the Spring IoC Container. It:
1. Creates beans
2. Manages dependencies
3. Handles lifecycle
4. Provides access to beans

### Different Implementation Types

```java
// 1. ClassPathXmlApplicationContext - Loads from XML on classpath
ApplicationContext context1 = new ClassPathXmlApplicationContext("beans.xml");

// 2. FileSystemXmlApplicationContext - Loads from file system
ApplicationContext context2 = new FileSystemXmlApplicationContext("C:/config/beans.xml");

// 3. AnnotationConfigApplicationContext - Java-based configuration
ApplicationContext context3 = new AnnotationConfigApplicationContext(AppConfig.class);

// 4. SpringApplication (Spring Boot) - Most modern way
SpringApplication.run(MyApplication.class, args);

// 5. WebApplicationContext - For web applications
ServletContext servletContext = ...;
WebApplicationContext context4 = new XmlWebApplicationContext("applicationContext.xml");
```

### Accessing Beans from Context

```java
ApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);

// Method 1: By class
UserService service = context.getBean(UserService.class);

// Method 2: By name (String) and class
UserService service = context.getBean("userService", UserService.class);

// Method 3: By name only
UserService service = (UserService) context.getBean("userService");

// Method 4: Check if bean exists
if (context.containsBean("userService")) {
    // Bean exists
}

// Method 5: Get all beans of a type
Map<String, UserService> beans = context.getBeansOfType(UserService.class);
```

---

# Beans - Foundation of Spring

## What is a Bean?

A **Bean** is an object instantiated, assembled, and managed by the Spring IoC container. It's the fundamental building block of a Spring application.

### Bean Characteristics

```java
@Component
public class MyBean {
    // 1. Instantiated by Spring
    // 2. Dependencies injected by Spring
    // 3. Lifecycle managed by Spring
    // 4. Singleton by default (one instance per container)
    // 5. Stored in ApplicationContext
}
```

### Bean vs Regular Java Object

```java
// REGULAR JAVA OBJECT
public class RegularService {
    private UserRepository repo;
    
    public RegularService() {
        // YOU create dependencies
        repo = new UserRepository();
    }
}

// Create it yourself
RegularService service = new RegularService();

---

// SPRING BEAN
@Component
public class BeanService {
    private final UserRepository repo;
    
    public BeanService(UserRepository repo) {
        // Spring provides dependencies
        this.repo = repo;
    }
}

// Spring creates it
ApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);
BeanService service = context.getBean(BeanService.class);
```

### Bean Metadata

When you declare a bean, Spring stores metadata about it:

```java
@Component
public class UserService {
    // Spring knows:
    // - Class: com.example.UserService
    // - Bean Name: "userService" (default)
    // - Scope: singleton (default)
    // - Constructor: UserService(UserRepository)
    // - Dependencies: UserRepository
}

// Access metadata
ApplicationContext context = ...;
BeanDefinition definition = context.getBeanDefinition("userService");

System.out.println("Class: " + definition.getBeanClassName());
System.out.println("Scope: " + definition.getScope());
System.out.println("Constructor Arguments: " + definition.getConstructorArgumentValues());
```

---

# Dependency Injection (DI)

## What is Dependency Injection?

DI is a technique where an object receives its dependencies from external sources rather than creating them itself.

### Three Types of Dependency Injection

## 1. Constructor Injection (Recommended ⭐)

Dependencies are provided through the constructor.

```java
@Service
public class OrderService {
    private final UserRepository userRepository;      // Immutable
    private final PaymentProcessor paymentProcessor;  // Immutable
    private final NotificationService notification;   // Immutable
    
    // Constructor Injection
    @Autowired
    public OrderService(UserRepository userRepository,
                       PaymentProcessor paymentProcessor,
                       NotificationService notification) {
        this.userRepository = userRepository;
        this.paymentProcessor = paymentProcessor;
        this.notification = notification;
    }
    
    public void placeOrder(Order order) {
        User user = userRepository.findById(order.getUserId());
        paymentProcessor.process(order.getPayment());
        notification.notifyUser(user);
    }
}
```

**Advantages:**
- ✅ **Immutability** - Use `final` keyword
- ✅ **Clear dependencies** - All visible in constructor
- ✅ **Easy to test** - Just pass mocks to constructor
- ✅ **Thread-safe** - Immutable objects are thread-safe
- ✅ **No null values** - All dependencies required
- ✅ **Fail fast** - Missing dependency fails at startup

**Disadvantages:**
- ❌ Long constructor for many dependencies (sign of refactoring needed)

**Unit Test Example:**

```java
@Test
public void testOrderService() {
    // Arrange - Create mocks
    UserRepository userRepoMock = mock(UserRepository.class);
    PaymentProcessor paymentMock = mock(PaymentProcessor.class);
    NotificationService notifyMock = mock(NotificationService.class);
    
    // Inject mocks via constructor
    OrderService service = new OrderService(userRepoMock, paymentMock, notifyMock);
    
    // Act & Assert
    Order order = new Order(...);
    service.placeOrder(order);
    
    verify(paymentMock).process(order.getPayment());
}
```

## 2. Setter Injection

Dependencies are provided through setter methods.

```java
@Service
public class ReportService {
    private UserRepository userRepository;
    private DataProcessor dataProcessor;
    
    @Autowired
    public void setUserRepository(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
    
    @Autowired
    public void setDataProcessor(DataProcessor dataProcessor) {
        this.dataProcessor = dataProcessor;
    }
    
    public void generateReport() {
        // Use userRepository and dataProcessor
    }
}
```

**Advantages:**
- ✅ Optional dependencies (can set later)
- ✅ Shorter constructors

**Disadvantages:**
- ❌ **Mutable** - Not thread-safe
- ❌ **Hidden dependencies** - Not visible at construction
- ❌ **Null checks needed** - Dependencies can be null
- ❌ **Order dependent** - Setters must be called in right order
- ❌ **Hard to test** - Must call multiple setter methods

❌ **NOT RECOMMENDED** for production code.

## 3. Field Injection (Discouraged ⚠️)

Dependencies are injected directly into fields.

```java
@Service
public class UserService {
    @Autowired
    private UserRepository userRepository;    // Direct field injection
    
    @Autowired
    private EmailService emailService;        // Direct field injection
    
    public void saveUser(User user) {
        userRepository.save(user);
        emailService.sendConfirmation(user);
    }
}
```

**Advantages:**
- ✅ Concise code
- ✅ Less boilerplate

**Disadvantages:**
- ❌ **Hard to test** - Requires reflection or special test runners
- ❌ **Hidden dependencies** - Not visible in code
- ❌ **Can be null** - Runtime NullPointerException
- ❌ **Tight coupling** - Hard to use outside Spring
- ❌ **Not immutable** - Can't use `final`
- ❌ **Violation of SRP** - Class depends on Spring framework

❌ **NOT RECOMMENDED** - use only for simple cases or testing.

## Qualifier Annotation - Resolving Multiple Candidates

When multiple beans implement the same interface, use `@Qualifier`:

```java
// Multiple implementations of PaymentProcessor
@Component
public class CreditCardProcessor implements PaymentProcessor {
    @Override
    public void process(Payment payment) {
        System.out.println("Processing via Credit Card");
    }
}

@Component
public class PayPalProcessor implements PaymentProcessor {
    @Override
    public void process(Payment payment) {
        System.out.println("Processing via PayPal");
    }
}

@Component
public class StripeProcessor implements PaymentProcessor {
    @Override
    public void process(Payment payment) {
        System.out.println("Processing via Stripe");
    }
}

// Usage with @Qualifier
@Service
public class OrderService {
    private final PaymentProcessor processor;
    
    // Specify which implementation to use
    @Autowired
    public OrderService(@Qualifier("creditCardProcessor") PaymentProcessor processor) {
        this.processor = processor;
    }
}

// Or with custom names
@Component("primary-payment")
public class CreditCardProcessor implements PaymentProcessor {
    // ...
}

@Service
public class OrderService {
    @Autowired
    public OrderService(@Qualifier("primary-payment") PaymentProcessor processor) {
        this.processor = processor;
    }
}
```

## Primary Annotation - Default Bean

Use `@Primary` to specify the default bean:

```java
// Default implementation
@Component
@Primary
public class PrimaryPaymentProcessor implements PaymentProcessor {
    @Override
    public void process(Payment payment) {
        System.out.println("Primary processor");
    }
}

// Other implementation
@Component
public class BackupPaymentProcessor implements PaymentProcessor {
    @Override
    public void process(Payment payment) {
        System.out.println("Backup processor");
    }
}

// Usage
@Service
public class OrderService {
    @Autowired
    private PaymentProcessor processor;  // Injects PrimaryPaymentProcessor
}
```

---

# Spring Annotations - Complete Reference

## Stereotype Annotations (Component Registration)

### @Component
Generic Spring component - any managed bean.

```java
@Component
public class CommonService {
    public void process() {
        // Generic service
    }
}

// Create multiple instances with names
@Component("service1")
public class NamedService {
}

@Component("service2")
public class AnotherService {
}
```

### @Service (Layer Semantic)
Business logic layer.

```java
@Service
public class UserService {
    private final UserRepository repository;
    
    public UserService(UserRepository repository) {
        this.repository = repository;
    }
    
    public User createUser(String name, String email) {
        User user = new User(name, email);
        return repository.save(user);
    }
    
    public User updateUser(Long id, User updates) {
        User user = repository.findById(id)
            .orElseThrow(() -> new UserNotFoundException(id));
        user.setName(updates.getName());
        user.setEmail(updates.getEmail());
        return repository.save(user);
    }
    
    public void deleteUser(Long id) {
        repository.deleteById(id);
    }
}
```

**Best For:**
- Business logic
- Transaction management
- Orchestration of repositories
- Complex domain operations

### @Repository (Data Access Layer)
Data access layer - includes database exception translation.

```java
@Repository
public class UserRepository {
    private final JdbcTemplate jdbcTemplate;
    
    public UserRepository(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }
    
    public User save(User user) {
        String sql = "INSERT INTO users (name, email) VALUES (?, ?)";
        KeyHolder keyHolder = new GeneratedKeyHolder();
        
        jdbcTemplate.update(con -> {
            PreparedStatement ps = con.prepareStatement(sql, new String[]{"id"});
            ps.setString(1, user.getName());
            ps.setString(2, user.getEmail());
            return ps;
        }, keyHolder);
        
        user.setId(keyHolder.getKey().longValue());
        return user;
    }
    
    public Optional<User> findById(Long id) {
        String sql = "SELECT * FROM users WHERE id = ?";
        try {
            User user = jdbcTemplate.queryForObject(sql, 
                new UserRowMapper(), id);
            return Optional.of(user);
        } catch (EmptyResultDataAccessException e) {
            return Optional.empty();
        }
    }
    
    public List<User> findAll() {
        String sql = "SELECT * FROM users";
        return jdbcTemplate.query(sql, new UserRowMapper());
    }
    
    public void deleteById(Long id) {
        String sql = "DELETE FROM users WHERE id = ?";
        jdbcTemplate.update(sql, id);
    }
    
    // Convert database row to User object
    private static class UserRowMapper implements RowMapper<User> {
        @Override
        public User mapRow(ResultSet rs, int rowNum) throws SQLException {
            return new User(
                rs.getLong("id"),
                rs.getString("name"),
                rs.getString("email")
            );
        }
    }
}

// Using Spring Data JPA (simpler)
@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByEmail(String email);
    List<User> findByNameContaining(String name);
}
```

**Best For:**
- Database operations
- Query methods
- Data access logic

### @Controller (Web Layer)
MVC web layer - returns views.

```java
@Controller
public class UserController {
    private final UserService userService;
    
    public UserController(UserService userService) {
        this.userService = userService;
    }
    
    @GetMapping("/users")
    public String listUsers(Model model) {
        List<User> users = userService.getAllUsers();
        model.addAttribute("users", users);
        return "users/list";  // Returns view
    }
    
    @GetMapping("/users/{id}")
    public String getUser(@PathVariable Long id, Model model) {
        User user = userService.findById(id);
        model.addAttribute("user", user);
        return "users/detail";  // Returns view
    }
    
    @PostMapping("/users")
    public String createUser(@ModelAttribute User user) {
        userService.createUser(user);
        return "redirect:/users";  // Redirect
    }
}
```

### @RestController (REST Layer)
REST API layer - returns JSON/XML (combines @Controller + @ResponseBody).

```java
@RestController
@RequestMapping("/api/users")
public class UserRestController {
    private final UserService userService;
    
    public UserRestController(UserService userService) {
        this.userService = userService;
    }
    
    // GET /api/users
    @GetMapping
    public ResponseEntity<List<User>> getAllUsers() {
        List<User> users = userService.getAllUsers();
        return ResponseEntity.ok(users);
    }
    
    // GET /api/users/{id}
    @GetMapping("/{id}")
    public ResponseEntity<User> getUser(@PathVariable Long id) {
        return userService.findById(id)
            .map(ResponseEntity::ok)
            .orElse(ResponseEntity.notFound().build());
    }
    
    // POST /api/users
    @PostMapping
    public ResponseEntity<User> createUser(@Valid @RequestBody User user) {
        User created = userService.createUser(user);
        return ResponseEntity
            .created(URI.create("/api/users/" + created.getId()))
            .body(created);
    }
    
    // PUT /api/users/{id}
    @PutMapping("/{id}")
    public ResponseEntity<User> updateUser(
            @PathVariable Long id,
            @Valid @RequestBody User updates) {
        User updated = userService.updateUser(id, updates);
        return ResponseEntity.ok(updated);
    }
    
    // DELETE /api/users/{id}
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteUser(@PathVariable Long id) {
        userService.deleteUser(id);
        return ResponseEntity.noContent().build();
    }
}
```

---

## Dependency Injection Annotations

### @Autowired
Automatically inject dependencies.

```java
@Service
public class OrderService {
    private final UserService userService;
    
    // Constructor injection (recommended)
    @Autowired
    public OrderService(UserService userService) {
        this.userService = userService;
    }
}

// Also works with required=false for optional dependencies
@Service
public class NotificationService {
    
    @Autowired(required = false)
    private EmailService emailService;  // Optional
    
    public void notify(String message) {
        if (emailService != null) {
            emailService.send(message);
        }
    }
}
```

### @Qualifier
Specify which bean to inject.

```java
@Service
public class PaymentService {
    private final PaymentProcessor processor;
    
    @Autowired
    public PaymentService(
        @Qualifier("creditCardProcessor") PaymentProcessor processor) {
        this.processor = processor;
    }
}
```

### @Lazy
Lazy initialization - bean created only when first needed.

```java
@Component
@Lazy
public class ExpensiveService {
    public ExpensiveService() {
        System.out.println("Creating expensive service");
        // Heavy initialization
    }
}

// Usage
@Service
public class MyService {
    @Autowired
    @Lazy
    private ExpensiveService service;  // Created only on first access
}
```

### @Inject (JSR-330)
Standard annotation from Java (alternative to @Autowired).

```java
import javax.inject.Inject;

@Component
public class MyService {
    private final UserRepository repository;
    
    @Inject  // Same as @Autowired
    public MyService(UserRepository repository) {
        this.repository = repository;
    }
}
```

---

## Bean Lifecycle Annotations

### @PostConstruct
Method called after bean initialization (after dependencies injected).

```java
@Service
public class DatabaseService {
    private DataSource dataSource;
    
    public DatabaseService(DataSource dataSource) {
        this.dataSource = dataSource;
    }
    
    @PostConstruct
    public void initialize() {
        System.out.println("Initializing database connection");
        // Setup connections
        // Load configuration
        // Start background tasks
    }
}
```

### @PreDestroy
Method called before bean destruction (when application stops).

```java
@Service
public class CacheService {
    private Cache cache;
    
    public void put(String key, Object value) {
        cache.put(key, value);
    }
    
    @PreDestroy
    public void cleanup() {
        System.out.println("Cleaning up cache resources");
        cache.clear();
        // Close connections
        // Save state
        // Release resources
    }
}
```

### Complete Lifecycle Example

```java
@Service
public class DataRepository {
    private Connection connection;
    
    // 1. Constructor - bean instantiation
    public DataRepository() {
        System.out.println("1. Constructor called");
    }
    
    // 2. Setter - property injection
    @Autowired
    public void setConnection(Connection connection) {
        System.out.println("2. Setters called - dependencies injected");
        this.connection = connection;
    }
    
    // 3. PostConstruct - after all initialization
    @PostConstruct
    public void init() {
        System.out.println("3. @PostConstruct - bean ready to use");
        // Connect to database
        // Load configuration
        // Start monitors
    }
    
    // 4. Use the bean
    public void save(Data data) {
        System.out.println("4. Bean in use");
        // Save data
    }
    
    // 5. PreDestroy - cleanup before shutdown
    @PreDestroy
    public void destroy() {
        System.out.println("5. @PreDestroy - cleanup");
        // Close connections
        // Save state
    }
}
```

---

## Configuration Annotations

### @Configuration
Declares a class as a source of bean definitions.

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
}
```

### @Bean
Defines a bean within @Configuration class.

```java
@Configuration
public class DataSourceConfiguration {
    
    // Create a DataSource bean
    @Bean
    public DataSource dataSource() {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl("jdbc:mysql://localhost:3306/mydb");
        config.setUsername("root");
        config.setPassword("password");
        config.setMaximumPoolSize(20);
        
        return new HikariDataSource(config);
    }
    
    // Use other bean as parameter
    @Bean
    public JdbcTemplate jdbcTemplate(DataSource dataSource) {
        return new JdbcTemplate(dataSource);
    }
    
    // Multiple ways to define beans
    @Bean(name = "userRepository")
    public UserRepository getUserRepository() {
        return new UserRepository();
    }
    
    // Initialization and destruction methods
    @Bean(initMethod = "initialize", destroyMethod = "shutdown")
    public DatabaseConnection connection() {
        return new DatabaseConnection();
    }
}
```

### @Scope
Define bean lifecycle scope.

```java
@Component
@Scope("singleton")  // Single instance for entire application (default)
public class SingletonBean {
}

@Component
@Scope("prototype")  // New instance every time
public class PrototypeBean {
}

@Component
@Scope("request")    // One instance per HTTP request (web only)
public class RequestScopedBean {
}

@Component
@Scope("session")    // One instance per HTTP session (web only)
public class SessionScopedBean {
}

// Usage
@Service
public class BeanTestService {
    @Autowired
    private SingletonBean singleton1;
    
    @Autowired
    private SingletonBean singleton2;
    
    public void testScopes() {
        System.out.println(singleton1 == singleton2);  // true - same instance
    }
}
```

---

## Property Annotations

### @Value
Inject property values.

```java
@Component
public class ApplicationProperties {
    
    // From application.properties file
    @Value("${app.name}")
    private String appName;
    
    @Value("${app.version}")
    private String appVersion;
    
    // From environment variables
    @Value("${SERVER_PORT:8080}")
    private int port;  // Default to 8080 if not found
    
    // Direct values
    @Value("admin")
    private String defaultRole;
    
    // Expressions
    @Value("#{systemProperties['user.timezone']}")
    private String timezone;
    
    // Collections
    @Value("${allowed.users:user1,user2,user3}")
    private List<String> allowedUsers;
    
    // Boolean values
    @Value("${feature.cache.enabled:true}")
    private boolean cacheEnabled;
    
    // Complex objects via SpEL
    @Value("#{T(java.lang.Math).PI}")
    private double pi;
    
    public void displayProperties() {
        System.out.println("App: " + appName + " v" + appVersion);
        System.out.println("Port: " + port);
        System.out.println("Role: " + defaultRole);
        System.out.println("Allowed Users: " + allowedUsers);
        System.out.println("Cache Enabled: " + cacheEnabled);
    }
}

// application.properties
/*
app.name=MyApplication
app.version=1.0.0
SERVER_PORT=9090
allowed.users=admin,user1,user2
feature.cache.enabled=false
*/
```

### @PropertySource
Load external properties file.

```java
@Configuration
@PropertySource("classpath:application.properties")
@PropertySource("classpath:database.properties")
public class ConfigurationLoader {
    
    @Value("${db.url}")
    private String dbUrl;
    
    @Value("${db.username}")
    private String dbUsername;
    
    @Value("${db.password}")
    private String dbPassword;
}
```

### @ConfigurationProperties
Map properties to a POJO.

```java
@Configuration
@ConfigurationProperties(prefix = "app.mail")
public class MailProperties {
    private String host;
    private int port;
    private String username;
    private String password;
    private boolean tls;
    
    // Getters and setters
    public String getHost() { return host; }
    public void setHost(String host) { this.host = host; }
    
    public int getPort() { return port; }
    public void setPort(int port) { this.port = port; }
    
    // ... more getters/setters
}

// application.properties
/*
app.mail.host=smtp.gmail.com
app.mail.port=587
app.mail.username=admin@example.com
app.mail.password=secret
app.mail.tls=true
*/

// Usage
@Service
public class EmailService {
    private final MailProperties mailProperties;
    
    public EmailService(MailProperties mailProperties) {
        this.mailProperties = mailProperties;
    }
    
    public void sendEmail(String to, String subject, String body) {
        System.out.println("Sending via: " + mailProperties.getHost());
    }
}
```

---

## Conditional Annotations

### @ConditionalOnProperty
Register bean only if property exists and matches value.

```java
@Component
@ConditionalOnProperty(
    name = "feature.analytics.enabled",
    havingValue = "true",
    matchIfMissing = false  // Don't register if property missing
)
public class AnalyticsService {
    public void trackEvent(String event) {
        System.out.println("Tracking: " + event);
    }
}

// In application.properties
// feature.analytics.enabled=true  // Bean will be created
```

### @ConditionalOnClass
Register bean if a class is on classpath.

```java
@Configuration
@ConditionalOnClass(JdbcTemplate.class)
public class JdbcConfiguration {
    
    @Bean
    public JdbcTemplate jdbcTemplate(DataSource dataSource) {
        return new JdbcTemplate(dataSource);
    }
}
```

### @ConditionalOnMissingBean
Register bean only if it doesn't already exist.

```java
@Configuration
public class DefaultBeansConfiguration {
    
    @Bean
    @ConditionalOnMissingBean
    public UserRepository userRepository() {
        // Only created if no other UserRepository bean exists
        return new UserRepository();
    }
}
```

---

## Web Request Annotations

### @RequestMapping
Map HTTP requests to handler methods.

```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    // GET /api/users
    @RequestMapping(method = RequestMethod.GET)
    public List<User> getAllUsers() {
    }
    
    // POST /api/users
    @RequestMapping(method = RequestMethod.POST)
    public User createUser(@RequestBody User user) {
    }
}

// Shorthand annotations
@RestController
@RequestMapping("/api/products")
public class ProductController {
    
    @GetMapping              // GET
    public List<Product> getAll() { }
    
    @GetMapping("/{id}")     // GET with parameter
    public Product getOne(@PathVariable Long id) { }
    
    @PostMapping             // POST
    public Product create(@RequestBody Product product) { }
    
    @PutMapping("/{id}")     // PUT
    public Product update(@PathVariable Long id, @RequestBody Product product) { }
    
    @DeleteMapping("/{id}")  // DELETE
    public void delete(@PathVariable Long id) { }
    
    @PatchMapping("/{id}")   // PATCH
    public Product patch(@PathVariable Long id, @RequestBody Product updates) { }
}
```

### Request Parameter Annotations

```java
@RestController
@RequestMapping("/api/search")
public class SearchController {
    
    // @PathVariable - from URL path
    @GetMapping("/users/{userId}/posts/{postId}")
    public Post getUserPost(@PathVariable Long userId, 
                           @PathVariable Long postId) {
    }
    
    // @RequestParam - from query string
    @GetMapping("/products")
    public List<Product> search(
            @RequestParam String category,
            @RequestParam(required = false) String sort,
            @RequestParam(defaultValue = "10") int limit) {
    }
    
    // @RequestBody - from request body (JSON)
    @PostMapping("/users")
    public User createUser(@RequestBody User user) {
    }
    
    // @RequestHeader - from HTTP headers
    @GetMapping("/data")
    public String getData(
            @RequestHeader("X-API-Key") String apiKey,
            @RequestHeader(value = "User-Agent", required = false) String userAgent) {
    }
    
    // @CookieValue - from cookies
    @GetMapping("/user-preference")
    public String getPreference(
            @CookieValue("userId") String userId,
            @CookieValue(value = "theme", defaultValue = "light") String theme) {
    }
    
    // @ModelAttribute - from form data
    @PostMapping("/form-submit")
    public String submitForm(@ModelAttribute User user) {
    }
}
```

### Validation Annotations

```java
import javax.validation.constraints.*;

@Data
public class User {
    
    @NotNull(message = "ID cannot be null")
    private Long id;
    
    @NotBlank(message = "Name is required")
    @Size(min = 2, max = 100, message = "Name must be 2-100 characters")
    private String name;
    
    @NotBlank
    @Email(message = "Email must be valid")
    private String email;
    
    @NotNull
    @Min(value = 0, message = "Age must be at least 0")
    @Max(value = 150, message = "Age must be less than 150")
    private Integer age;
    
    @Pattern(regexp = "^[0-9]{10}$", message = "Phone must be 10 digits")
    private String phone;
    
    @PastOrPresent(message = "Birth date cannot be in future")
    private LocalDate birthDate;
    
    @AssertTrue(message = "User must accept terms")
    private boolean acceptsTerms;
}

@RestController
public class UserController {
    
    @PostMapping("/users")
    public ResponseEntity<User> createUser(@Valid @RequestBody User user) {
        // If validation fails, Spring automatically returns 400 Bad Request
        // with validation error details
        return ResponseEntity.ok(user);
    }
}

// Custom exception handler for validation errors
@RestControllerAdvice
public class ValidationExceptionHandler {
    
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> handleValidationExceptions(
            MethodArgumentNotValidException ex) {
        
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getAllErrors().forEach(error -> {
            String fieldName = ((FieldError) error).getField();
            String errorMessage = error.getDefaultMessage();
            errors.put(fieldName, errorMessage);
        });
        
        return ResponseEntity.badRequest().body(errors);
    }
}
```

---

## Meta Annotations & Custom Annotations

### Creating Custom Annotations

```java
// Define custom annotation for marking admin-only endpoints
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface AdminOnly {
    String value() default "Admin access required";
}

// Use it
@RestController
public class AdminController {
    
    @AdminOnly
    @GetMapping("/admin/users")
    public List<User> getAllUsers() {
        // Only accessible to admins
    }
}

// Process the annotation with AOP
@Component
@Aspect
public class AdminSecurityAspect {
    
    @Before("@annotation(adminOnly)")
    public void checkAdminAccess(JoinPoint joinPoint, AdminOnly adminOnly) 
        throws AccessDeniedException {
        
        // Check if current user is admin
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        boolean isAdmin = auth.getAuthorities().stream()
            .anyMatch(a -> a.getAuthority().equals("ROLE_ADMIN"));
        
        if (!isAdmin) {
            throw new AccessDeniedException(adminOnly.value());
        }
    }
}
```

### Meta-Annotation Example

```java
// Create a meta-annotation
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Component
@Transactional
@Validated
public @interface ServiceLayer {
}

// Use it on service classes
@ServiceLayer
public class UserService {
    // Automatically gets @Component, @Transactional, @Validated
    // No need to repeat them
}
```

---

# Bean Configuration Methods

## 1. XML Configuration (Legacy)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd">
    
    <!-- Simple bean definition -->
    <bean id="userRepository" 
          class="com.example.repository.UserRepository"/>
    
    <!-- Constructor injection -->
    <bean id="userService" 
          class="com.example.service.UserService">
        <constructor-arg ref="userRepository"/>
    </bean>
    
    <!-- Setter injection -->
    <bean id="emailService" 
          class="com.example.service.EmailService">
        <property name="smtpHost" value="smtp.gmail.com"/>
        <property name="smtpPort" value="587"/>
        <property name="username" value="${mail.username}"/>
        <property name="password" value="${mail.password}"/>
    </bean>
    
    <!-- List injection -->
    <bean id="notificationService" 
          class="com.example.service.NotificationService">
        <property name="channels">
            <list>
                <bean class="com.example.Channel" >
                    <constructor-arg value="EMAIL"/>
                </bean>
                <bean class="com.example.Channel">
                    <constructor-arg value="SMS"/>
                </bean>
            </list>
        </property>
    </bean>
    
    <!-- Singleton scope -->
    <bean id="singletonBean" 
          class="com.example.SingletonService"
          scope="singleton"/>
    
    <!-- Prototype scope -->
    <bean id="prototypeBean"
          class="com.example.PrototypeService"
          scope="prototype"/>
</beans>
```

## 2. Annotation-Based Configuration (Modern)

```java
// Application entry point
@SpringBootApplication
@ComponentScan(basePackages = {
    "com.example.service",
    "com.example.repository",
    "com.example.controller"
})
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}

// Services marked with @Service
@Service
public class UserService {
    private final UserRepository repository;
    
    public UserService(UserRepository repository) {
        this.repository = repository;
    }
}

// Repositories marked with @Repository
@Repository
public class UserRepository {
    private final JdbcTemplate jdbcTemplate;
    
    public UserRepository(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }
}
```

## 3. Java Configuration (@Configuration)

```java
@Configuration
public class DataSourceConfiguration {
    
    // Create database connection pool
    @Bean
    public DataSource dataSource(
            @Value("${db.url}") String url,
            @Value("${db.username}") String username,
            @Value("${db.password}") String password) {
        
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl(url);
        config.setUsername(username);
        config.setPassword(password);
        config.setMaximumPoolSize(20);
        config.setMinimumIdle(5);
        
        return new HikariDataSource(config);
    }
    
    // Create JdbcTemplate
    @Bean
    public JdbcTemplate jdbcTemplate(DataSource dataSource) {
        return new JdbcTemplate(dataSource);
    }
    
    // Create EntityManagerFactory
    @Bean
    public LocalContainerEntityManagerFactoryBean entityManagerFactory(
            DataSource dataSource) {
        
        LocalContainerEntityManagerFactoryBean factory = 
            new LocalContainerEntityManagerFactoryBean();
        
        factory.setDataSource(dataSource);
        factory.setPackagesToScan("com.example.entity");
        factory.setJpaVendorAdapter(new HibernateJpaVendorAdapter());
        
        return factory;
    }
    
    // Create TransactionManager
    @Bean
    public PlatformTransactionManager transactionManager(
            EntityManagerFactory emf) {
        return new JpaTransactionManager(emf);
    }
}

@Configuration
public class RepositoryConfiguration {
    
    @Bean
    public UserRepository userRepository(JdbcTemplate jdbcTemplate) {
        return new UserRepository(jdbcTemplate);
    }
}

@Configuration
public class ServiceConfiguration {
    
    @Bean
    public UserService userService(UserRepository repository) {
        return new UserService(repository);
    }
}
```

## 4. Hybrid Configuration

```java
// XML file for third-party beans
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd">
    
    <bean id="externalService" 
          class="com.external.ThirdPartyService">
        <property name="apiKey" value="${external.api.key}"/>
    </bean>
</beans>

// Java config that imports XML
@Configuration
@ImportResource("classpath:external-beans.xml")
@ComponentScan(basePackages = "com.example")
public class HybridConfiguration {
    
    @Bean
    public MyService myService(ExternalService externalService) {
        return new MyService(externalService);
    }
}
```

---

# Bean Lifecycle Management

## Complete Bean Lifecycle

```
┌─────────────────────────────────────────────┐
│  1. INSTANTIATION                           │
│  - Spring calls constructor                 │
│  - Creates bean instance                    │
└─────────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────────┐
│  2. POPULATE PROPERTIES                     │
│  - Setter injection                         │
│  - Field injection                          │
└─────────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────────┐
│  3. SET BEAN NAME & FACTORY                 │
│  - BeanNameAware.setBeanName()              │
│  - BeanFactoryAware.setBeanFactory()        │
└─────────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────────┐
│  4. PRE-INITIALIZATION (BeanPostProcessor)  │
│  - postProcessBeforeInitialization()        │
│  - Proxy creation (for AOP)                 │
└─────────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────────┐
│  5. INITIALIZATION CALLBACKS                │
│  - InitializingBean.afterPropertiesSet()    │
│  - @PostConstruct methods                   │
│  - init-method from @Bean                   │
└─────────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────────┐
│  6. POST-INITIALIZATION (BeanPostProcessor) │
│  - postProcessAfterInitialization()         │
│  - Final proxy adjustments                  │
└─────────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────────┐
│  7. BEAN READY FOR USE                      │
│  - Available in ApplicationContext          │
│  - Can be injected into other beans         │
└─────────────────────────────────────────────┘
           ↓ (when ApplicationContext closes)
┌─────────────────────────────────────────────┐
│  8. DESTRUCTION CALLBACKS                   │
│  - DisposableBean.destroy()                 │
│  - @PreDestroy methods                      │
│  - destroy-method from @Bean                │
└─────────────────────────────────────────────┘
```

## Lifecycle Example - Complete Flow

```java
@Component
@Slf4j
public class LifecycleBean implements InitializingBean, DisposableBean, 
                                     BeanNameAware, BeanFactoryAware {
    
    private String name;
    private BeanFactory beanFactory;
    
    // Step 1: Constructor
    public LifecycleBean() {
        log.info("1. CONSTRUCTOR - Bean instantiated");
    }
    
    // Step 2: Setter for dependencies
    @Autowired
    public void setDependency(SomeDependency dependency) {
        log.info("2. SETTER INJECTION - Dependencies populated");
    }
    
    // Step 3: Set bean name (from BeanNameAware)
    @Override
    public void setBeanName(String name) {
        this.name = name;
        log.info("3. SET BEAN NAME - Bean name: {}", name);
    }
    
    // Step 4: Set bean factory (from BeanFactoryAware)
    @Override
    public void setBeanFactory(BeanFactory beanFactory) throws BeansException {
        this.beanFactory = beanFactory;
        log.info("4. SET BEAN FACTORY - BeanFactory set");
    }
    
    // Step 5: PostConstruct annotation (called before AfterPropertiesSet)
    @PostConstruct
    public void postConstruct() {
        log.info("5a. @POST_CONSTRUCT - Custom initialization");
    }
    
    // Step 6: InitializingBean interface
    @Override
    public void afterPropertiesSet() throws Exception {
        log.info("5b. AFTER_PROPERTIES_SET - All properties initialized");
    }
    
    // Bean is ready to use
    public void doSomething() {
        log.info("6. BEAN IN USE - Executing business logic");
    }
    
    // Step 7: PreDestroy annotation (called before destroy)
    @PreDestroy
    public void preDestroy() {
        log.info("7a. @PRE_DESTROY - Custom cleanup");
    }
    
    // Step 8: DisposableBean interface
    @Override
    public void destroy() throws Exception {
        log.info("7b. DESTROY - Cleaning up resources");
    }
}

// Custom BeanPostProcessor to intercept lifecycle
@Component
@Slf4j
public class CustomBeanPostProcessor implements BeanPostProcessor {
    
    @Override
    public Object postProcessBeforeInitialization(Object bean, String beanName) {
        if (bean instanceof LifecycleBean) {
            log.info("5. PRE-INITIALIZATION PROCESSOR - Before @PostConstruct");
        }
        return bean;
    }
    
    @Override
    public Object postProcessAfterInitialization(Object bean, String beanName) {
        if (bean instanceof LifecycleBean) {
            log.info("6. POST-INITIALIZATION PROCESSOR - After @PostConstruct");
        }
        return bean;
    }
}

// Test the lifecycle
@SpringBootTest
public class LifecycleTest {
    
    @Autowired
    private LifecycleBean bean;
    
    @Test
    public void testLifecycle() {
        bean.doSomething();
    }
}

// Output:
// 1. CONSTRUCTOR - Bean instantiated
// 2. SETTER INJECTION - Dependencies populated
// 3. SET BEAN NAME - Bean name: lifecycleBean
// 4. SET BEAN FACTORY - BeanFactory set
// 5. PRE-INITIALIZATION PROCESSOR - Before @PostConstruct
// 5a. @POST_CONSTRUCT - Custom initialization
// 5b. AFTER_PROPERTIES_SET - All properties initialized
// 6. POST-INITIALIZATION PROCESSOR - After @PostConstruct
// 6. BEAN IN USE - Executing business logic
// 7a. @PRE_DESTROY - Custom cleanup
// 7b. DESTROY - Cleaning up resources
```

---

# Advanced Concepts

## 1. Profiles

```java
// Configuration for development
@Configuration
@Profile("dev")
public class DevelopmentConfiguration {
    
    @Bean
    public DataSource dataSource() {
        System.out.println("Creating development H2 database");
        // In-memory H2 database
        return new H2DataSource();
    }
    
    @Bean
    public LogLevel logLevel() {
        return LogLevel.DEBUG;
    }
}

// Configuration for production
@Configuration
@Profile("prod")
public class ProductionConfiguration {
    
    @Bean
    public DataSource dataSource(
            @Value("${db.prod.url}") String url,
            @Value("${db.prod.user}") String user,
            @Value("${db.prod.password}") String password) {
        
        System.out.println("Creating production database");
        // Real production database
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl(url);
        config.setUsername(user);
        config.setPassword(password);
        return new HikariDataSource(config);
    }
    
    @Bean
    public LogLevel logLevel() {
        return LogLevel.INFO;
    }
}

// Using profiles
@RestController
public class DatabaseController {
    
    @GetMapping("/db-info")
    @Profile("dev")
    public String devDatabaseInfo() {
        return "Development database - H2";
    }
    
    @GetMapping("/db-info")
    @Profile("prod")
    public String prodDatabaseInfo() {
        return "Production database - MySQL";
    }
}

// Activate profile
@SpringBootTest(properties = "spring.profiles.active=dev")
public class DevelopmentTest {
}

// In application.properties
// spring.profiles.active=dev
```

## 2. Event-Driven Architecture

```java
// Custom event
public class UserRegisteredEvent extends ApplicationEvent {
    private final User user;
    private final LocalDateTime registeredAt;
    
    public UserRegisteredEvent(Object source, User user) {
        super(source);
        this.user = user;
        this.registeredAt = LocalDateTime.now();
    }
    
    public User getUser() { return user; }
    public LocalDateTime getRegisteredAt() { return registeredAt; }
}

// Event publisher
@Service
@Slf4j
public class UserService {
    private final UserRepository repository;
    private final ApplicationEventPublisher eventPublisher;
    
    public UserService(UserRepository repository, 
                      ApplicationEventPublisher eventPublisher) {
        this.repository = repository;
        this.eventPublisher = eventPublisher;
    }
    
    public User registerUser(User user) {
        User saved = repository.save(user);
        
        // Publish event - listeners will be notified asynchronously
        eventPublisher.publishEvent(new UserRegisteredEvent(this, saved));
        
        log.info("User registered: {}", saved.getEmail());
        return saved;
    }
}

// Event listener 1 - Send welcome email
@Component
@Slf4j
public class WelcomeEmailListener {
    
    @EventListener
    public void onUserRegistered(UserRegisteredEvent event) {
        User user = event.getUser();
        log.info("Sending welcome email to: {}", user.getEmail());
        // Send email logic
    }
}

// Event listener 2 - Update analytics
@Component
@Slf4j
public class AnalyticsListener {
    
    @EventListener
    public void onUserRegistered(UserRegisteredEvent event) {
        log.info("Updating analytics for new user registration");
        // Update analytics logic
    }
}

// Event listener 3 - Send SMS notification
@Component
@Slf4j
public class SmsNotificationListener {
    
    @EventListener
    public void onUserRegistered(UserRegisteredEvent event) {
        User user = event.getUser();
        log.info("Sending SMS to: {}", user.getPhone());
        // Send SMS logic
    }
}

// Asynchronous event listener
@Component
@Slf4j
public class AsyncAuditListener {
    
    @EventListener
    @Async
    public void onUserRegistered(UserRegisteredEvent event) {
        log.info("Auditing user registration (asynchronously)");
        // This runs in a separate thread
        try {
            Thread.sleep(2000);  // Simulate long-running task
            log.info("Audit complete");
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}

// Enable async processing
@Configuration
@EnableAsync
public class AsyncConfiguration {
}
```

## 3. ObjectProvider - Lazy Dependency Injection

```java
// Resolve circular dependencies or optional beans
@Service
@Slf4j
public class ServiceB {
    private final ObjectProvider<ServiceA> serviceAProvider;
    
    public ServiceB(ObjectProvider<ServiceA> serviceAProvider) {
        this.serviceAProvider = serviceAProvider;
    }
    
    public void doSomething() {
        // Lazy injection - ServiceA created only when accessed
        ServiceA serviceA = serviceAProvider.getIfAvailable();
        
        if (serviceA != null) {
            serviceA.process();
        } else {
            log.warn("ServiceA not available");
        }
    }
}

// Multiple beans
@Service
public class ProcessorService {
    private final ObjectProvider<PaymentProcessor> processors;
    
    public ProcessorService(ObjectProvider<PaymentProcessor> processors) {
        this.processors = processors;
    }
    
    public void processAllPayments(List<Payment> payments) {
        // Iterate through all PaymentProcessor beans
        processors.forEach(processor -> {
            payments.forEach(processor::process);
        });
    }
}
```

## 4. Aspect-Oriented Programming (AOP)

```java
// Aspect for logging and timing
@Aspect
@Component
@Slf4j
public class PerformanceMonitoringAspect {
    
    // Pointcut - defines where advice applies
    @Pointcut("execution(* com.example.service.*.*(..))")
    public void serviceLayer() {
    }
    
    // Before advice
    @Before("serviceLayer()")
    public void logMethodEntry(JoinPoint joinPoint) {
        String methodName = joinPoint.getSignature().getName();
        log.info("Entering method: {}", methodName);
    }
    
    // After returning advice
    @AfterReturning(pointcut = "serviceLayer()", returning = "result")
    public void logMethodExit(JoinPoint joinPoint, Object result) {
        String methodName = joinPoint.getSignature().getName();
        log.info("Exiting method: {} with result: {}", methodName, result);
    }
    
    // Around advice - most powerful
    @Around("serviceLayer()")
    public Object monitorExecutionTime(ProceedingJoinPoint joinPoint) 
        throws Throwable {
        
        long startTime = System.currentTimeMillis();
        String methodName = joinPoint.getSignature().getName();
        
        try {
            // Execute actual method
            Object result = joinPoint.proceed();
            return result;
        } finally {
            long endTime = System.currentTimeMillis();
            long executionTime = endTime - startTime;
            log.info("Method {} executed in {} ms", methodName, executionTime);
        }
    }
    
    // After throwing advice
    @AfterThrowing(pointcut = "serviceLayer()", throwing = "exception")
    public void handleException(JoinPoint joinPoint, Exception exception) {
        String methodName = joinPoint.getSignature().getName();
        log.error("Exception in method {}: {}", methodName, exception.getMessage());
    }
}

// Transactional aspect
@Aspect
@Component
public class TransactionAspect {
    
    @Around("@annotation(com.example.Transactional)")
    public Object manageTransaction(ProceedingJoinPoint joinPoint) 
        throws Throwable {
        
        Transaction transaction = TransactionManager.begin();
        try {
            Object result = joinPoint.proceed();
            transaction.commit();
            return result;
        } catch (Exception e) {
            transaction.rollback();
            throw e;
        }
    }
}
```

---

# Practical Examples

## Complete Multi-Layer Application

```java
// 1. ENTITY LAYER
@Data
@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(unique = true)
    @Email
    private String email;
    
    @NotBlank
    private String name;
    
    @JsonIgnore
    private String passwordHash;
    
    private LocalDateTime createdAt;
    
    @PrePersist
    protected void onCreate() {
        createdAt = LocalDateTime.now();
    }
}

// 2. REPOSITORY LAYER
@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByEmail(String email);
    List<User> findByNameContaining(String name);
    boolean existsByEmail(String email);
}

// 3. SERVICE LAYER
@Service
@Slf4j
public class UserService {
    private final UserRepository repository;
    private final PasswordEncoder passwordEncoder;
    private final ApplicationEventPublisher eventPublisher;
    
    @Autowired
    public UserService(UserRepository repository,
                      PasswordEncoder passwordEncoder,
                      ApplicationEventPublisher eventPublisher) {
        this.repository = repository;
        this.passwordEncoder = passwordEncoder;
        this.eventPublisher = eventPublisher;
    }
    
    @Transactional
    public User registerUser(UserRegistrationRequest request) {
        // Check if user already exists
        if (repository.existsByEmail(request.getEmail())) {
            throw new UserAlreadyExistsException(request.getEmail());
        }
        
        // Create user
        User user = new User();
        user.setEmail(request.getEmail());
        user.setName(request.getName());
        user.setPasswordHash(passwordEncoder.encode(request.getPassword()));
        
        // Save to database
        User saved = repository.save(user);
        log.info("User registered: {}", saved.getEmail());
        
        // Publish event for listeners
        eventPublisher.publishEvent(new UserRegisteredEvent(this, saved));
        
        return saved;
    }
    
    public User getUserByEmail(String email) {
        return repository.findByEmail(email)
            .orElseThrow(() -> new UserNotFoundException(email));
    }
    
    @Transactional
    public User updateUser(Long id, UserUpdateRequest request) {
        User user = repository.findById(id)
            .orElseThrow(() -> new UserNotFoundException("" + id));
        
        if (request.getName() != null) {
            user.setName(request.getName());
        }
        
        return repository.save(user);
    }
    
    @Transactional
    public void deleteUser(Long id) {
        if (!repository.existsById(id)) {
            throw new UserNotFoundException("" + id);
        }
        repository.deleteById(id);
        log.info("User deleted: {}", id);
    }
}

// 4. CONTROLLER LAYER
@RestController
@RequestMapping("/api/users")
@Validated
@Slf4j
public class UserRestController {
    private final UserService userService;
    
    @Autowired
    public UserRestController(UserService userService) {
        this.userService = userService;
    }
    
    @PostMapping("/register")
    public ResponseEntity<UserResponse> registerUser(
            @Valid @RequestBody UserRegistrationRequest request) {
        
        User user = userService.registerUser(request);
        
        return ResponseEntity
            .created(URI.create("/api/users/" + user.getId()))
            .body(UserResponse.from(user));
    }
    
    @GetMapping("/{id}")
    public ResponseEntity<UserResponse> getUser(@PathVariable Long id) {
        User user = userService.getUserById(id);
        return ResponseEntity.ok(UserResponse.from(user));
    }
    
    @GetMapping
    public ResponseEntity<List<UserResponse>> searchUsers(
            @RequestParam(required = false) String name) {
        
        List<User> users = name != null ?
            userService.searchByName(name) :
            userService.getAllUsers();
        
        return ResponseEntity.ok(
            users.stream()
                .map(UserResponse::from)
                .collect(Collectors.toList())
        );
    }
    
    @PutMapping("/{id}")
    public ResponseEntity<UserResponse> updateUser(
            @PathVariable Long id,
            @Valid @RequestBody UserUpdateRequest request) {
        
        User user = userService.updateUser(id, request);
        return ResponseEntity.ok(UserResponse.from(user));
    }
    
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteUser(@PathVariable Long id) {
        userService.deleteUser(id);
        return ResponseEntity.noContent().build();
    }
}

// 5. EVENT LISTENERS
@Component
@Slf4j
public class UserRegistrationListeners {
    
    @EventListener
    public void sendWelcomeEmail(UserRegisteredEvent event) {
        User user = event.getUser();
        log.info("Sending welcome email to: {}", user.getEmail());
        // Implementation
    }
    
    @EventListener
    @Async
    public void updateAnalytics(UserRegisteredEvent event) {
        log.info("Updating analytics");
        // Implementation
    }
}

// 6. EXCEPTION HANDLERS
@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {
    
    @ExceptionHandler(UserNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleUserNotFound(
            UserNotFoundException ex) {
        
        return ResponseEntity
            .status(HttpStatus.NOT_FOUND)
            .body(new ErrorResponse("USER_NOT_FOUND", ex.getMessage()));
    }
    
    @ExceptionHandler(UserAlreadyExistsException.class)
    public ResponseEntity<ErrorResponse> handleUserAlreadyExists(
            UserAlreadyExistsException ex) {
        
        return ResponseEntity
            .status(HttpStatus.CONFLICT)
            .body(new ErrorResponse("USER_EXISTS", ex.getMessage()));
    }
    
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidationErrors(
            MethodArgumentNotValidException ex) {
        
        String errors = ex.getBindingResult()
            .getAllErrors()
            .stream()
            .map(ObjectError::getDefaultMessage)
            .collect(Collectors.joining(", "));
        
        return ResponseEntity
            .status(HttpStatus.BAD_REQUEST)
            .body(new ErrorResponse("VALIDATION_ERROR", errors));
    }
}

// 7. CONFIGURATION
@Configuration
public class AppConfiguration {
    
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
    
    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
}

// 8. APPLICATION CLASS
@SpringBootApplication
public class UserManagementApplication {
    public static void main(String[] args) {
        SpringApplication.run(UserManagementApplication.class, args);
    }
}
```

---

## Summary

| Topic | Key Points |
|-------|-----------|
| **IoC** | Control of object creation transferred to framework |
| **Container** | ApplicationContext manages beans and dependencies |
| **Beans** | Objects instantiated and managed by Spring |
| **DI** | Constructor > Setter > Field (in terms of preference) |
| **@Annotations** | Declarative way to configure Spring |
| **Lifecycle** | Instantiation → Initialization → Use → Destruction |
| **Scopes** | Singleton (default), Prototype, Request, Session |
| **AOP** | Cross-cutting concerns without code pollution |
| **Profiles** | Environment-specific configurations |
| **Events** | Loose coupling via event publishing/listening |

---

## Best Practices Checklist

✅ Use constructor injection for mandatory dependencies  
✅ Keep dependencies immutable (use `final`)  
✅ Use @Service, @Repository, @Controller for clarity  
✅ Leverage @Configuration for complex bean setup  
✅ Use @Value or @ConfigurationProperties for externalized config  
✅ Validate input with @Valid and constraint annotations  
✅ Use @Qualifier when multiple implementations exist  
✅ Implement proper exception handling with @RestControllerAdvice  
✅ Use @Transactional for database operations  
✅ Keep business logic out of controllers  
✅ Write unit tests with mocked dependencies  
✅ Use profiles for environment-specific setup  
✅ Monitor bean lifecycle with logging  
✅ Avoid field injection in production code  
✅ Use events for loose coupling between components
