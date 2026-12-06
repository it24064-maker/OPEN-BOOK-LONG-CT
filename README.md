# OPEN-BOOK-LONG-CT

# Spring Boot Cognitive Skills Assessment

**GitHub Repository:** [YOUR_GITHUB_REPO_URL_HERE]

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
