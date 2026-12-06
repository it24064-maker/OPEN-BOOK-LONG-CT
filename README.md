# Spring Boot Cognitive Skills Assessment

**GitHub Repository:** [[[YOUR_GITHUB_REPO_URL_HERE]](https://github.com/it24064-maker/OPEN-BOOK-LONG-CT/edit/main/README.md)](https://github.com/it24064-maker/OPEN-BOOK-LONG-CT/blob/main/README.md)

---

## Q1. Framework Basics (Main Class)

### Errors Identified
1. **Missing `@SpringBootApplication` annotation:** `@SpringBootApplication` is missing above the `DemoApplication` class declaration.
2. **Missing `args` parameter in `SpringApplication.run()`:** The `args` parameter (`String[] args`) of the `main` method was not passed into `SpringApplication.run()`.
3. **Missing Import Statements:** Required import packages for `SpringApplication` and `@SpringBootApplication` were not included.

### Why the Application will Fail to Start
Without the `@SpringBootApplication` annotation, Spring Boot cannot recognize this class as the main entry point of the application. This annotation combines three core features:
* `@EnableAutoConfiguration` (starts auto-configuration)
* `@ComponentScan` (scans for Spring components and beans)
* `@SpringBootConfiguration` (marks the class as a configuration class)

Without it, the embedded web server will not launch and no Spring beans will be initialized in the context.

### Corrected Code
```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

---

## Q2. Annotation: Stereotypes

### Errors Identified
1. **Misuse of `@Repository` on Service Class:** `OrderService` is annotated with `@Repository`, whereas business logic classes should use `@Service`.
2. **Missing Stereotype Annotation on Repository:** `OrderRepository` has no Spring annotation (`@Repository`), so Spring does not register it as a bean.
3. **Missing Import Statements:** Required packages (`@Service`, `@Repository`, `List`, `ArrayList`) are not imported.

### Why Injection Fails
Spring's IoC container only creates and manages beans for classes annotated with stereotype annotations (`@Component`, `@Service`, `@Repository`, etc.). Because `OrderRepository` lacks `@Repository`, no bean of type `OrderRepository` exists in the application context, causing Spring to throw an `UnsatisfiedDependencyException` when trying to autowire it into `OrderService`.

### Corrected Code
*(Note: Both public classes must be placed in separate `.java` files.)*

**OrderService.java**
```java
import java.util.List;
import org.springframework.stereotype.Service;

@Service
public class OrderService {

    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}
```

**OrderRepository.java**
```java
import java.util.ArrayList;
import java.util.List;
import org.springframework.stereotype.Repository;

@Repository
public class OrderRepository {

    public List<Order> findAll() {
        return new ArrayList<>();
    }
}
```

---

## Q3. Dependency Injection

### Errors Identified
1. **Calling an `@Autowired` Field Inside the Constructor:** `gateway.init()` is invoked inside `PaymentService()` while `gateway` uses field injection.
2. **Missing Import Statements:** `@Service`, `@Autowired`, and `@PostConstruct` imports are missing.

### Runtime Error & Cause
* **Runtime Error:** `NullPointerException` during application startup.
* **Why it Happens:** In Spring's bean lifecycle, the class constructor is executed *before* field-level `@Autowired` dependencies are injected. Consequently, `gateway` is still `null` when `gateway.init()` executes inside the constructor.

### Corrected Code

**Fix 1: Using Constructor Injection**
```java
import org.springframework.stereotype.Service;

@Service
public class PaymentService {

    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        this.gateway.init();
    }
}
```

**Fix 2: Using `@PostConstruct` Lifecycle Callback**
```java
import jakarta.annotation.PostConstruct;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    @PostConstruct
    public void init() {
        gateway.init();
    }
}
```

---

## Q4. Dependency Injection: Ambiguity

### Errors Identified
1. **Ambiguous Bean Injection:** Two beans (`EmailNotifier` and `SmsNotifier`) implement the `Notifier` interface, and `AlertService` injects `Notifier` without specifying which implementation to choose.
2. **Missing Import Statements:** Required Spring annotations (`@Component`, `@Service`, `@Primary`, `@Qualifier`) are not imported.

### Startup Exception & Cause
* **Startup Exception:** `NoUniqueBeanDefinitionException` (wrapped inside `UnsatisfiedDependencyException`).
* **Why it Happens:** Spring performs dependency injection by type first. Since two candidate beans match the `Notifier` type and neither is prioritized or qualified, Spring fails to resolve the dependency and aborts startup.

### Corrected Code

**Fix 1: Using `@Primary` on the Default Bean**
```java
import org.springframework.context.annotation.Primary;
import org.springframework.stereotype.Component;

@Primary
@Component
public class EmailNotifier implements Notifier {
    public void send(String msg) {
        // email implementation
    }
}
```

**Fix 2: Using `@Qualifier` at the Injection Point**
```java
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.stereotype.Service;

@Service
public class AlertService {

    private final Notifier notifier;

    public AlertService(@Qualifier("smsNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
```

---

## Q5. IoC: Bean Configuration

### Errors Identified
1. **Manual Instantiation of Configuration Class:** `ReportService` calls `new AppConfig().dataSource()` directly instead of injecting the `DataSource` bean.
2. **Missing Dependency Injection in `ReportService`:** `ReportService` does not declare a `DataSource` dependency for Spring to inject.
3. **Missing Import Statements:** `@Configuration`, `@Bean`, `@Service`, `DataSource`, and `HikariDataSource` imports are missing.

### How This Violates IoC & Causes Multiple Instances
Inversion of Control (IoC) requires the Spring container to manage object creation and lifecycle. Calling `new AppConfig()` creates an unmanaged plain Java object outside the Spring context, bypassing Spring's CGLIB proxy interception. As a result, every invocation of `new AppConfig().dataSource()` instantiates a brand-new `HikariDataSource` connection pool instead of reusing the singleton bean managed by Spring.

### Corrected Code

**AppConfig.java**
```java
import javax.sql.DataSource;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import com.zaxxer.hikari.HikariDataSource;

@Configuration
public class AppConfig {

    @Bean
    public DataSource dataSource() {
        return new HikariDataSource();
    }
}
```

**ReportService.java**
```java
import javax.sql.DataSource;
import org.springframework.stereotype.Service;

@Service
public class ReportService {

    private final DataSource dataSource;

    public ReportService(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public void run() {
        // use injected dataSource
    }
}
```

---

## Q6. JPA: Entity Mapping

### Errors Identified
1. **Missing `@Id` Annotation:** The `id` field is not marked with `@Id`, which is mandatory for every JPA entity to define its primary key.
2. **Syntax Error (Missing Semicolon):** The statement `private String email` is missing a terminating semicolon (`;`), causing a compilation error.
3. **Missing `@GeneratedValue` & Imports:** Auto-generated primary keys require `@GeneratedValue`, and JPA annotations (`@Entity`, `@Id`, `@Column`, `@GeneratedValue`) must be imported.

### Why Entity Mapping Fails
Without a semicolon, the Java compiler rejects the class. Even if fixed, JPA/Hibernate requires every `@Entity` class to specify a primary key field with `@Id`; otherwise, application startup fails with an `AnnotationException: No identifier specified for entity`.

### Corrected Code
```java
import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(name = "email")
    private String email;

    public Student() {}
}
```

---

## Q7. JPA: Repository

### Errors Identified
1. **Declared as `class` Instead of `interface`:** `StudentRepository` is defined as a `class` rather than an `interface`.
2. **Missing ID Type in `JpaRepository` Generics:** `JpaRepository<Student>` provides only one type argument instead of two (`JpaRepository<Student, Long>`).
3. **Derived Query Parameter Mismatch:** `findByNameAndAge(String name)` includes two properties (`Name` and `Age`) in the method name, but accepts only one parameter instead of two (`String name, Integer age`).

### Why Repository Creation Fails
Spring Data JPA generates repository implementations dynamically at runtime using JDK dynamic proxies, which requires the repository to be an `interface`. Additionally, `JpaRepository<T, ID>` strictly expects both the entity type and primary key type, and derived query methods must match the exact number and order of properties specified in the method name (assuming `Student` has an `age` field).

### Corrected Code
```java
import java.util.List;
import org.springframework.data.jpa.repository.JpaRepository;

public interface StudentRepository extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, Integer age);
}
```

---

## Q8. JDBC

### Errors Identified
1. **SQL Injection Vulnerability:** User input (`city`) is concatenated directly into the SQL string (`"... WHERE city = '" + city + "'"`), allowing attackers to inject malicious SQL commands.
2. **Resource Management Leak:** `Connection`, `Statement`, and `ResultSet` are never closed, which exhausts database connections and memory under load.
3. **Missing Import Statements:** JDBC classes (`Connection`, `PreparedStatement`, `ResultSet`, `DriverManager`, `SQLException`) and `List`/`ArrayList` need to be imported.

### Why This Implementation is Unsafe
String concatenation treats user input as executable SQL code rather than data, exposing the database to unauthorized access or data loss. Furthermore, failing to close JDBC resources in a `finally` block or `try-with-resources` block leaves connections open even when exceptions occur, eventually crashing the application due to connection pool exhaustion.

### Corrected Code
```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;

public List<String> getNames(String city) throws SQLException {
    String sql = "SELECT name FROM users WHERE city = ?";
    List<String> names = new ArrayList<>();

    try (Connection conn = DriverManager.getConnection(url, user, pass);
         PreparedStatement stmt = conn.prepareStatement(sql)) {

        stmt.setString(1, city);

        try (ResultSet rs = stmt.executeQuery()) {
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }
    return names;
}
```

---

## Q9. REST API: Controller

### Errors Identified
1. **Wrong Controller Annotation (`@Controller` instead of `@RestController`):** `@Controller` treats return values as HTML view names rather than JSON responses.
2. **Missing `@PathVariable` on `id`:** `getUser(Long id)` lacks `@PathVariable`, so `{id}` from `/api/users/5` is not bound to the parameter.
3. **Missing `@RequestBody` on `user`:** `create(User user)` lacks `@RequestBody`, so the incoming JSON payload is not deserialized into the `User` object.

### Why `GET /api/users/5` and `POST /api/users` Fail
* **`GET /api/users/5`:** Without `@PathVariable`, `id` remains `null`. Furthermore, without `@RestController` (or `@ResponseBody`), Spring attempts to resolve a view template named after the returned `User` object, throwing a `TemplateInputException`.
* **`POST /api/users`:** Without `@RequestBody`, Spring attempts to bind form/query parameters instead of reading the HTTP JSON body, resulting in a `User` object with all `null` fields.

### Corrected Code
```java
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }

    @PostMapping
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
}
```

---

## Q10. REST API: HTTP Semantics and Error Handling

### Errors Identified
1. **Unsafe `Optional.get()` Call:** Calling `repo.findById(id).get()` without checking existence throws `NoSuchElementException` if the product is not found.
2. **Improper HTTP Method & URI for Deletion:** Using `@PostMapping("/delete/{id}")` violates RESTful API conventions; deletion should use `@DeleteMapping("/{id}")`.
3. **Inappropriate HTTP Status Codes:** Returning `"deleted"` sends `200 OK` instead of `204 No Content`, and missing records trigger a `500 Internal Server Error` instead of `404 Not Found`.

### Why This Violates REST & Error-Handling Standards
RESTful APIs rely on standard HTTP verbs (`GET`, `POST`, `PUT`, `DELETE`) on resource nouns (`/api/products/{id}`) rather than action verbs in the URI (`/delete/{id}`). Moreover, exposing unhandled `NoSuchElementException` errors returns misleading `500` server errors to clients instead of proper `404 Not Found` responses.

### Corrected Code
```java
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public ResponseEntity<Product> get(@PathVariable Long id) {
        return repo.findById(id)
                .map(ResponseEntity::ok)
                .orElseGet(() -> ResponseEntity.notFound().build());
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        if (!repo.existsById(id)) {
            return ResponseEntity.notFound().build();
        }
        repo.deleteById(id);
        return ResponseEntity.noContent().build();
    }
}
```
