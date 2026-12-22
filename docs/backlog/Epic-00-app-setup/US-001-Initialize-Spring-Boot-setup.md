# US-001: Initialize Spring Boot Modular Monolith Project

**Epic:** Epic 0 – Application Setup & Foundation  
**Type:** Technical Story  
**Module:** `common` (Root)

## User Story
As a developer, I want a clean Spring Boot (Java 17) project initialized with the modular monolith package layout so that all future features can be built inside strict module boundaries.

## Scope
* Create Maven (or Gradle) project with Java 21 and Spring Boot.
* Add core dependencies: `spring-boot-starter-web`, `spring-boot-starter-data-jpa`, `spring-boot-starter-validation`, `mariadb-java-client`, `lombok` (optional).
* Establish base package structure:
  * `com.api.ticketnest`
  * `com.api.ticketnest`
* Add `.gitignore`, `README.md`, and a basic `/api/v1/health` endpoint.

## Acceptance Criteria
- [ ] Project compiles and boots locally without errors using Java 21.
- [ ] Package folders exist for `common`, `identity`, `catalog`, and `booking`.
- [ ] `GET /api/v1/health` returns `200 OK` with `{"status": "UP"}`.
- [ ] Repository has a clean initial commit with `.gitignore` excluding `target/`, `.idea/`, and local env files.