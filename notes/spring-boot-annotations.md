# Spring Boot Annotations — Practical Notes

> **Goal:** Understand the most commonly used Spring and Spring Boot annotations by purpose, behavior, and practical usage—not just memorize definitions.
>
> Examples use a booking application and modern Spring Boot conventions. Some annotations come from Spring Framework, Spring Data JPA, Jakarta Persistence, Jakarta Validation, or Spring Security rather than Spring Boot itself.

## Table of Contents

1. [Spring Beans and the ApplicationContext](#1-spring-beans-and-the-applicationcontext)
2. [Component Stereotypes: `@Component`, `@Service`, `@Repository`](#2-component-stereotypes-component-service-repository)
3. [A Practical Layered Application](#3-a-practical-layered-application)
4. [Application and Configuration Annotations](#4-application-and-configuration-annotations)
5. [Web and REST Annotations](#5-web-and-rest-annotations)
6. [Dependency Injection Annotations](#6-dependency-injection-annotations)
7. [JPA, Repository, and Transaction Annotations](#7-jpa-repository-and-transaction-annotations)
8. [Validation Annotations](#8-validation-annotations)
9. [Exception Handling Annotations](#9-exception-handling-annotations)
10. [Configuration and Properties Annotations](#10-configuration-and-properties-annotations)
11. [Scheduling and Asynchronous Processing](#11-scheduling-and-asynchronous-processing)
12. [Testing Annotations](#12-testing-annotations)
13. [Spring Security Annotations](#13-spring-security-annotations)
14. [Interview Cheat Sheet](#14-interview-cheat-sheet)
15. [Common Interview Traps](#15-common-interview-traps)
16. [Self-Test](#16-self-test)

---

## 1. Spring Beans and the ApplicationContext

Java does not automatically create and manage application objects in the way Spring does. Spring's **IoC container**—usually accessed through the `ApplicationContext`—creates, configures, wires, and manages Spring beans.

A **bean** is an object managed by Spring.

Common ways to register beans include:

- Component scanning of classes annotated with stereotypes such as `@Component`, `@Service`, and `@Repository`.
- Explicit bean definitions using `@Bean` methods in configuration classes.
- Framework infrastructure, such as Spring Data repository implementations and auto-configuration.

### Typical startup flow

1. Spring Boot starts the application and creates the application context.
2. Component scanning discovers eligible components in configured packages.
3. Configuration and auto-configuration contribute bean definitions.
4. Spring creates beans and resolves their dependencies.
5. Spring MVC registers request mappings.
6. The application starts accepting requests.

**Key idea:** For Spring-managed dependencies, use dependency injection instead of manually creating them with `new`.

---

## 2. Component Stereotypes: `@Component`, `@Service`, `@Repository`

### `@Component`

A generic stereotype annotation for a Spring-managed component. It allows a class to be discovered through component scanning and registered as a bean.

```java
import org.springframework.stereotype.Component;

@Component
public class BookingHelper {

    public String generateBookingCode() {
        return "BOOK-" + System.currentTimeMillis();
    }
}
```

A service can inject it:

```java
@Service
public class BookingService {

    private final BookingHelper helper;

    public BookingService(BookingHelper helper) {
        this.helper = helper;
    }

    public String createBooking() {
        return helper.generateBookingCode();
    }
}
```

**Interview answer:** `@Component` is a generic stereotype used to mark a class as a Spring-managed bean. Spring can discover it through component scanning and register it in the application context.

### `@Service`

A specialization of `@Component` used to identify service-layer or business-logic classes.

```java
import org.springframework.stereotype.Service;

@Service
public class BookingService {

    public String createBooking() {
        return "Booking created";
    }
}
```

- Communicates the class's role to developers.
- Is discovered and registered as a Spring bean.
- Does **not** automatically make the class transactional; use `@Transactional` where needed.

**Interview answer:** `@Service` is a specialized `@Component` used to identify service-layer classes that contain business logic.

### `@Repository`

A specialization of `@Component` used for data-access classes.

```java
import org.springframework.stereotype.Repository;

@Repository
public class BookingRepository {

    public String findBookingById(Long id) {
        // Database access logic
        return "Booking " + id;
    }
}
```

Spring's persistence exception-translation infrastructure can translate certain persistence-specific exceptions into Spring's `DataAccessException` hierarchy.

**Interview answer:** `@Repository` identifies data-access classes. In addition to bean discovery, it supports persistence exception translation into Spring's unified data-access exception hierarchy.

### Comparison

| Annotation | Main role | Special behavior / note |
|---|---|---|
| `@Component` | General-purpose bean | Component scanning |
| `@Service` | Business logic | Semantic service-layer role |
| `@Repository` | Data access | Supports persistence exception translation |
| `@Controller` | MVC web layer | Handles web requests |
| `@RestController` | REST API | Controller + response-body handling |

`@Service` and `@Repository` are specializations of `@Component`. Their primary difference from the generic annotation is their intended meaning and, for repositories, exception-translation support.

---

## 3. A Practical Layered Application

### Request flow

```text
HTTP Client
    |
    v
BookingController  (@RestController)
    |
    v
BookingService     (@Service)
    |
    v
BookingRepository  (@Repository)
    |
    v
Database
```

Each layer has a distinct responsibility:

- **Controller:** Receives HTTP requests, binds request data, and returns responses.
- **Service:** Applies business rules and coordinates work.
- **Repository:** Reads and writes persistent data.
- **Database:** Stores application state.

### Controller

```java
@RestController
@RequestMapping("/api/bookings")
public class BookingController {

    private final BookingService bookingService;

    public BookingController(BookingService bookingService) {
        this.bookingService = bookingService;
    }

    @PostMapping
    public String createBooking() {
        return bookingService.createBooking();
    }
}
```

### Service

```java
@Service
public class BookingService {

    private final BookingRepository bookingRepository;

    public BookingService(BookingRepository bookingRepository) {
        this.bookingRepository = bookingRepository;
    }

    public String createBooking() {
        return bookingRepository.saveBooking();
    }
}
```

### Repository

```java
@Repository
public class BookingRepository {

    public String saveBooking() {
        // In a real application, save through JPA or JDBC
        return "Booking saved successfully";
    }
}
```

Spring discovers and manages these beans, injects the dependencies, and maps the HTTP endpoint. A request flows from the controller to the service to the repository, then the response returns to the client.

> In Spring Data JPA, repository interfaces are usually detected and implemented by Spring Data automatically. You generally do not write the implementation or need to annotate the interface with `@Repository`.

---

## 4. Application and Configuration Annotations

| Annotation | Purpose | Typical use |
|---|---|---|
| `@SpringBootApplication` | Main application annotation; combines Boot configuration, auto-configuration, and component scanning | Main class |
| `@Configuration` | Declares a configuration class | Bean setup |
| `@Bean` | Registers the object returned by a method as a bean | Third-party/custom objects |
| `@ComponentScan` | Configures component scanning | Bean discovery |
| `@Import` | Imports configuration or classes | Modular configuration |
| `@Profile` | Activates beans/configuration for a profile | Dev/test/prod |
| `@PropertySource` | Adds a properties file to Spring's Environment | Custom config |

### `@SpringBootApplication`

```java
@SpringBootApplication
public class BookingApplication {

    public static void main(String[] args) {
        SpringApplication.run(BookingApplication.class, args);
    }
}
```

It combines:

- `@SpringBootConfiguration` — marks a Spring Boot configuration source.
- `@EnableAutoConfiguration` — enables configuration based on classpath dependencies and application settings.
- `@ComponentScan` — discovers components in the application's package and subpackages by default.

**Why place the main class in the root package?** Default component scanning can then discover the application's subpackages without extra configuration.

### `@Configuration` and `@Bean`

```java
@Configuration
public class AppConfig {

    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
}
```

- `@Configuration` marks a class as a source of bean definitions.
- `@Bean` registers the returned object as a Spring bean.
- Useful for classes from third-party libraries that you cannot annotate yourself.

A full `@Configuration` class normally uses proxying to preserve container-managed behavior between calls to its `@Bean` methods. With `@Configuration(proxyBeanMethods = false)` or lite configuration, direct method calls do not receive the same interception behavior.

---

## 5. Web and REST Annotations

| Annotation | Purpose |
|---|---|
| `@RestController` | REST controller whose handler return values are written to the response body |
| `@Controller` | MVC controller, often used with view rendering |
| `@RequestMapping` | General request mapping |
| `@GetMapping` | Maps HTTP GET |
| `@PostMapping` | Maps HTTP POST |
| `@PutMapping` | Maps HTTP PUT |
| `@PatchMapping` | Maps HTTP PATCH |
| `@DeleteMapping` | Maps HTTP DELETE |
| `@PathVariable` | Reads a URI path variable |
| `@RequestParam` | Reads a query/form parameter |
| `@RequestBody` | Deserializes the HTTP request body |
| `@ResponseBody` | Writes a handler return value to the response body |
| `@ResponseStatus` | Sets an HTTP response status |
| `@RequestHeader` | Reads an HTTP header |
| `@CookieValue` | Reads a cookie |
| `@ModelAttribute` | Binds request values to an object or exposes a model attribute |
| `@CrossOrigin` | Configures CORS at controller/method level |

### Practical example

```java
@RestController
@RequestMapping("/api/bookings")
public class BookingController {

    @GetMapping("/{id}")
    public String getBooking(
            @PathVariable Long id,
            @RequestParam(defaultValue = "false") boolean details) {

        return "Booking ID: " + id + ", details: " + details;
    }

    @PostMapping
    public String createBooking(@RequestBody BookingRequest request) {
        return "Created booking for " + request.getCustomerName();
    }
}
```

Example request:

```http
GET /api/bookings/25?details=true
```

Binding:

- `id` → `25`
- `details` → `true`

### `@Controller` vs `@RestController`

```java
@Controller
public class PageController {

    @GetMapping("/home")
    public String home() {
        return "home";
    }
}
```

In a traditional MVC application, this can resolve to a view named `home`.

```java
@RestController
public class ApiController {

    @GetMapping("/home")
    public String home() {
        return "home";
    }
}
```

This returns the literal response body `home`.

`@RestController` is effectively:

```java
@Controller
@ResponseBody
```

---

## 6. Dependency Injection Annotations

| Annotation | Purpose |
|---|---|
| `@Autowired` | Injects a dependency |
| `@Qualifier` | Selects a specific bean candidate |
| `@Primary` | Makes a bean the preferred candidate |
| `@Lazy` | Delays bean initialization/resolution |
| `@Value` | Injects a property or expression |
| `@Resource` | Jakarta resource injection, commonly by name |
| `@Inject` | Standard dependency injection annotation |

### Constructor injection (recommended for required dependencies)

```java
@Service
public class BookingService {

    private final BookingRepository repository;

    public BookingService(BookingRepository repository) {
        this.repository = repository;
    }
}
```

If a class has only one constructor, Spring does not require `@Autowired` on it.

Benefits:

- Dependencies are explicit.
- Fields can be `final`.
- Easier unit testing.
- The class cannot be constructed without required dependencies.

### `@Autowired` field injection

```java
@Service
public class BookingService {

    @Autowired
    private BookingRepository repository;
}
```

This works, but constructor injection is generally preferred for required dependencies.

### `@Qualifier`

When multiple implementations exist:

```java
@Component("emailNotification")
public class EmailNotification implements Notification {
}
```

```java
@Component("smsNotification")
public class SmsNotification implements Notification {
}
```

Choose one explicitly:

```java
@Service
public class BookingService {

    private final Notification notification;

    public BookingService(
            @Qualifier("emailNotification")
            Notification notification) {
        this.notification = notification;
    }
}
```

### `@Primary`

```java
@Component
@Primary
public class EmailNotification implements Notification {
}
```

If multiple beans match a single-bean dependency, Spring prefers the `@Primary` candidate for ordinary injection.

**Interview distinction:**

- `@Primary` establishes a preferred candidate.
- `@Qualifier` narrows the candidates explicitly.

---

## 7. JPA, Repository, and Transaction Annotations

### Common persistence annotations

| Annotation | Purpose |
|---|---|
| `@Entity` | Maps a class as a JPA entity |
| `@Table` | Configures the database table |
| `@Id` | Marks the primary key |
| `@GeneratedValue` | Configures ID generation |
| `@Column` | Configures a column |
| `@Transient` | Excludes a field from JPA persistence |
| `@OneToOne` | One-to-one relationship |
| `@OneToMany` | One-to-many relationship |
| `@ManyToOne` | Many-to-one relationship |
| `@ManyToMany` | Many-to-many relationship |
| `@JoinColumn` | Specifies a foreign-key/join column |
| `@JoinTable` | Configures a join table |
| `@Enumerated` | Maps an enum |
| `@Version` | Supports optimistic locking |

### Entity example

```java
@Entity
@Table(name = "bookings")
public class Booking {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String customerName;

    @Enumerated(EnumType.STRING)
    private BookingStatus status;
}
```

### Spring Data repository annotations

| Annotation | Purpose |
|---|---|
| `@Query` | Defines a repository query |
| `@Modifying` | Marks a modifying query |
| `@Param` | Binds a named query parameter |
| `@Lock` | Configures a repository query lock |
| `@EntityGraph` | Specifies a fetch graph |

Example:

```java
@Repository
public interface BookingRepository
        extends JpaRepository<Booking, Long> {

    List<Booking> findByStatus(BookingStatus status);

    @Query("SELECT b FROM Booking b WHERE b.customerName = :name")
    List<Booking> findByCustomerName(@Param("name") String name);
}
```

### `@Transactional`

```java
@Service
public class BookingService {

    private final BookingRepository repository;

    public BookingService(BookingRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public void confirmBooking(Long id) {
        Booking booking = repository.findById(id)
                .orElseThrow();

        booking.setStatus(BookingStatus.CONFIRMED);
    }
}
```

`@Transactional` enables declarative transaction behavior through Spring's transaction infrastructure. It can define transaction boundaries, propagation, isolation, read-only hints, and rollback rules.

### Proxy and self-invocation trap

```java
public void methodA() {
    methodB();
}

@Transactional
public void methodB() {
    // Transactional operation
}
```

In typical proxy-based Spring transaction management, if `methodA()` is called through the proxy and invokes `methodB()` directly on the same object, that internal call bypasses the proxy. The transaction interceptor usually will not be applied to `methodB()` as a separate proxied invocation.

**Interview answer:** `@Transactional` typically works through a Spring proxy. Calls entering through the proxy are intercepted; self-invocation can bypass that interception.

---

## 8. Validation Annotations

Common Jakarta Bean Validation annotations:

| Annotation | Purpose |
|---|---|
| `@Valid` | Triggers validation of an object |
| `@Validated` | Spring validation support, including method validation |
| `@NotNull` | Value cannot be null |
| `@NotBlank` | String cannot be null or whitespace |
| `@NotEmpty` | String/collection cannot be empty |
| `@Size` | Defines size limits |
| `@Min` | Minimum numeric value |
| `@Max` | Maximum numeric value |
| `@Email` | Checks email format |
| `@Pattern` | Regex constraint |
| `@Positive` | Positive numeric value |

Example DTO:

```java
public class BookingRequest {

    @NotBlank
    private String customerName;

    @Email
    @NotBlank
    private String email;

    @Min(1)
    private int numberOfGuests;

    // getters and setters
}
```

Controller:

```java
@PostMapping
public String createBooking(@Valid @RequestBody BookingRequest request) {
    return bookingService.createBooking();
}
```

Validation errors can be handled through Spring MVC exception handling.

**Dependency note:** In a typical Spring Boot project, add `spring-boot-starter-validation` to use these constraints with Boot's validation integration.

---

## 9. Exception Handling Annotations

| Annotation | Purpose |
|---|---|
| `@ExceptionHandler` | Handles a specified exception in MVC |
| `@ControllerAdvice` | Shared/global MVC exception handling |
| `@RestControllerAdvice` | Shared/global REST exception handling |
| `@ResponseStatus` | Assigns an HTTP status |
| `@InitBinder` | Customizes MVC data binding |

Example:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(BookingNotFoundException.class)
    public ResponseEntity<String> handleNotFound(
            BookingNotFoundException ex) {

        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)
                .body(ex.getMessage());
    }
}
```

This avoids repeating exception handling in every controller. Spring routes matching exceptions to the appropriate handler.

---

## 10. Configuration and Properties Annotations

| Annotation | Purpose |
|---|---|
| `@ConfigurationProperties` | Binds structured configuration |
| `@EnableConfigurationProperties` | Registers configuration properties classes |
| `@ConditionalOnProperty` | Conditional configuration based on a property |
| `@ConditionalOnClass` | Conditional configuration based on a class being present |
| `@ConditionalOnMissingBean` | Configures a bean only if a matching bean is absent |
| `@ConditionalOnBean` | Conditional configuration based on a bean being present |

`application.properties`:

```properties
booking.expiration-minutes=30
booking.allow-rebooking=true
```

Properties class:

```java
@ConfigurationProperties(prefix = "booking")
public class BookingProperties {

    private int expirationMinutes;
    private boolean allowRebooking;

    // getters and setters
}
```

Register it:

```java
@SpringBootApplication
@EnableConfigurationProperties(BookingProperties.class)
public class BookingApplication {
}
```

Spring binds the configuration values to the object.

For related configuration values, `@ConfigurationProperties` is usually cleaner than scattering many `@Value` annotations across the codebase.

---

## 11. Scheduling and Asynchronous Processing

| Annotation | Purpose |
|---|---|
| `@EnableScheduling` | Enables scheduled tasks |
| `@Scheduled` | Schedules method execution |
| `@EnableAsync` | Enables asynchronous method execution |
| `@Async` | Executes supported method calls asynchronously |

Enable the features:

```java
@SpringBootApplication
@EnableScheduling
@EnableAsync
public class BookingApplication {
}
```

Scheduled task:

```java
@Component
public class BookingCleanupJob {

    @Scheduled(cron = "0 0 * * * *")
    public void cleanExpiredBookings() {
        System.out.println("Cleaning expired bookings");
    }
}
```

Async email:

```java
@Service
public class EmailService {

    @Async
    public void sendConfirmationEmail() {
        // Send email
    }
}
```

**Note:** Async calls commonly rely on proxies too. A method calling its own `@Async` method directly may not execute asynchronously as expected. Configure an appropriate executor for production workloads.

---

## 12. Testing Annotations

| Annotation | Purpose |
|---|---|
| `@SpringBootTest` | Loads the Spring application context for integration testing |
| `@WebMvcTest` | Focuses on MVC/controller testing |
| `@DataJpaTest` | Tests JPA repository and persistence configuration |
| `@MockitoBean` | Overrides a Spring bean with a Mockito mock in supported modern Spring Test versions |
| `@MockBean` | Older Spring Boot testing annotation for adding/replacing mocks; deprecated in newer Boot versions |
| `@Test` | JUnit test method |
| `@BeforeEach` | Runs before each test |
| `@AfterEach` | Runs after each test |

Example:

```java
@SpringBootTest
class BookingServiceTest {

    @Autowired
    private BookingService bookingService;

    @Test
    void shouldCreateBooking() {
        // Test application behavior
    }
}
```

`@SpringBootTest` loads a broad context, so it can be slower than focused unit tests. Use the smallest test setup that adequately verifies the behavior.

---

## 13. Spring Security Annotations

| Annotation | Purpose |
|---|---|
| `@EnableMethodSecurity` | Enables method-level authorization |
| `@PreAuthorize` | Checks authorization before method execution |
| `@PostAuthorize` | Checks authorization after method execution |
| `@Secured` | Role-based method security |
| `@RolesAllowed` | Standard role-based method security |

Example:

```java
@Service
public class BookingService {

    @PreAuthorize("hasRole('ADMIN')")
    public void cancelAnyBooking(Long id) {
        // Cancel booking
    }
}
```

Method security must be enabled and configured for these annotations to take effect.

---

## 14. Interview Cheat Sheet

| Interview question | Concise answer |
|---|---|
| What is `@Component`? | Generic Spring-managed component stereotype |
| What is `@Service`? | Business-logic stereotype |
| What is `@Repository`? | Data-access stereotype with persistence exception-translation support |
| What is `@Controller`? | Spring MVC controller |
| What is `@RestController`? | Controller with response-body handling |
| What is `@Autowired`? | Dependency injection |
| What is `@Bean`? | Explicit bean registration through a factory method |
| What is `@Configuration`? | Configuration class containing bean definitions |
| What is `@Transactional`? | Declarative transaction management |
| What is `@Entity`? | JPA entity mapping |
| What is `@RequestBody`? | HTTP body deserialization |
| What is `@PathVariable`? | URL path-variable binding |
| What is `@RequestParam`? | Query/form parameter binding |
| What is `@Valid`? | Triggers validation |
| What is `@ExceptionHandler`? | Handles selected MVC exceptions |
| What is `@Async`? | Asynchronous execution through Spring infrastructure |
| What is `@Scheduled`? | Scheduled task execution |

---

## 15. Common Interview Traps

1. **`@Service` does not automatically enable transactions.** Add `@Transactional` where required.
2. **`@Repository` is more than a naming convention.** Spring persistence exception translation can apply to repository beans.
3. **`@RestController` is not the same as `@Controller`.** Its return values are written to the response body by default.
4. **`@Autowired` is not mandatory on a single constructor.** Spring can use it automatically.
5. **`@Primary` and `@Qualifier` are not identical.** One establishes a preferred candidate; the other selects/narrows candidates explicitly.
6. **`@Bean` and `@Component` are different registration styles.** `@Component` marks a class for scanning; `@Bean` registers the object returned by a method.
7. **`@Transactional` is proxy-based by default in common Spring configurations.** Self-invocation can bypass interception.
8. **`@SpringBootApplication` is a composition annotation.** It combines Boot configuration, auto-configuration, and component scanning.
9. **Spring Data JPA repository interfaces usually need no handwritten implementation.** Spring Data creates the implementation.
10. **Annotations need the relevant framework infrastructure and dependencies.** An annotation alone may not activate the feature.

---

## 16. Self-Test

Try answering these without looking at the notes.

1. Which annotation is the generic stereotype for a Spring-managed component?
2. What is the main semantic purpose of `@Service`?
3. What extra behavior is associated with `@Repository`?
4. What does `@RestController` combine?
5. Which annotation reads a URL path segment such as `/bookings/15`?
6. Why can self-invocation bypass `@Transactional` behavior?
7. Which annotation manually registers a returned object as a Spring bean?
8. Which injection style is generally preferred for required dependencies, and why?

### Answers

1. `@Component`.
2. Identifies business-logic/service-layer classes.
3. Supports persistence exception translation.
4. `@Controller` and `@ResponseBody`.
5. `@PathVariable`.
6. The internal call can bypass the Spring proxy/interceptor.
7. `@Bean`.
8. Constructor injection: dependencies are explicit, fields can be final, and testing is easier.

---

## Suggested practical revision order

1. `@Component`, `@Service`, `@Repository`
2. `@SpringBootApplication`, `@Configuration`, `@Bean`
3. `@RestController`, mapping annotations, `@RequestBody`, `@PathVariable`, `@RequestParam`
4. Constructor injection, `@Qualifier`, `@Primary`
5. `@Entity`, `@Id`, relationships, Spring Data repositories
6. `@Transactional`, proxies, propagation, rollback rules
7. `@Valid`, exception handling, properties
8. Async, scheduling, testing, and security annotations

**Best revision method:** Build a small Booking API, add one annotation group at a time, run it, and explain what Spring does at startup and when a request arrives.
