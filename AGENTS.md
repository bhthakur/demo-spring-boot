# AI Agent Instructions

This is a minimal Maven-based Spring Boot web application.

## Project overview
- Java 17 Spring Boot application.
- Maven build with `spring-boot-starter-web`.
- Main entry point: `com.example.demo.DemoApplication`.
- Simple REST controller: `com.example.demo.HelloController` returns `Hello, World!` at `/`.
- Basic test: `src/test/java/com/example/demo/DemoApplicationTests.java` using `@SpringBootTest`.

## Useful commands
- Build: `./mvnw test` if Maven wrapper exists, otherwise `mvn test`
- Run locally: `./mvnw spring-boot:run` or `mvn spring-boot:run`
- Package: `mvn package`

## Agent guidance
- Keep changes aligned with Maven and Spring Boot conventions.
- Prefer small, incremental changes for this demo project.
- Use `src/main/java` for application code and `src/test/java` for tests.
- Do not create unrelated top-level files or directories unless the user requests project expansion.
