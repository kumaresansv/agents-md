# Project: Spring Boot 4 Multi-Module (AGENTS.md)

## Tech Stack & Naming
- **Group ID:** `org.cubery.<PROJECT_NAME>` (Always replace `<PROJECT_NAME>` with the current root project name).
- **Runtime:** Java 21+ / Spring Boot 4.0 (Spring Framework 7.0).
- **Build Tool:** Gradle 9.x using **Groovy DSL** (`build.gradle`).
- **Plugins:** `groovy-gradle-plugin` used in `buildSrc` for shared build logic.

## Multi-Module Architecture
The project is split into functional boundaries to enable artifact sharing:

1.  **`:service-models` (The Library)**
    - **Intent:** To be published as a standalone artifact for external services.
    - **Plugin Rule:** Apply `java-library` and `maven-publish`. 
    - **🚫 DO NOT** apply the `org.springframework.boot` plugin here (prevents executable JAR packaging).
    - **Publishing:** Define a `publishing` block to push this module to a Maven repository for other external projects to consume.
    - **Usage:** Use `api` for dependencies needed by consumers (e.g., `jakarta.validation-api`).

2.  **`:service-app` (The Executable)**
    - **Intent:** The main Spring Boot runtime.
    - **Plugin Rule:** Apply `org.springframework.boot` and `io.spring.dependency-management`.
    - **Dependency:** Must include `implementation project(':service-models')`.


## Core Commands
- Build all modules: `./gradlew build`
- Run service: `./gradlew :app-service:bootRun`
- Publish models locally: `./gradlew :shared-models:publishToMavenLocal`
- Clean and Test: `./gradlew clean test`

## Rules & Guardrails
- ✅ **Always:** Ensure the `group` in `build.gradle` follows the `org.cubery.[name]` pattern.
- ✅ **Always:** Keep the `:service-models` module thin; it must not contain business logic or DB drivers.
- 🚫 **Never:** Use field injection (`@Autowired`).
- 🚫 **Never:** Commit code that fails `./gradlew :shared-models:build`.