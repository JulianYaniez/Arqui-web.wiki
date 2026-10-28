# Definition of Done (DoD) & Workflow Guidelines

This document outlines the mandatory technical requirements and workflow rules that every task must meet before being merged into the main codebase.

### 1. Git & Branching Strategy
* **No direct commits:** Never push directly to the `tpe_final` branch. All changes must go through a Pull Request.
* **Branch naming:** Always isolate your work by creating a new branch originating from `tpe_final`. 
  * Use `feature/<us-code>-<kebab-case-description>` for new requirements.
  * Use `fix/<us-code>-<kebab-case-description>` for bug resolutions.
  * *Example:* `git checkout -b feature/venue-crud tpe_final`

### 2. Commit Message Conventions
* Commits must follow the **Conventional Commits** standard.
* **Format:** `<type>: <description in imperative/infinitive>`
* **Allowed types:** `feat` (new feature), `fix` (bug fix), `chore` (configuration/dependencies), `refactor` (code restructuring), `test` (adding tests).
* *Examples:*
  * `feat: add ticket reservation logic`
  * `fix: correct database port mapping`
  * `chore: update maven dependencies`

### 3. Compilation & Execution
* **Clean build:** The code must compile successfully without errors or unresolved dependencies using Maven (`mvn clean package -Dmaven.test.skip=true`).
* **Container health:** The modified microservice must successfully start within the unified `docker-compose.yaml` environment without throwing startup exceptions, missing environment variables, or database connection errors.

### 4. API & Code Quality Standards
* **RESTful compliance:** Endpoints must adhere to REST principles and strictly match the agreed OpenAPI (Swagger) contracts (exact paths, HTTP methods, request parameters, and HTTP status codes like 200, 201, 400, 404).
* **Input validation:** All incoming request payloads (DTOs) must be validated using Jakarta annotations (e.g., `@NotNull`, `@NotBlank`, `@Min`). Controllers must intercept and handle validation failures gracefully.
* **Standardized exceptions:** Do not return raw stack traces to the client. Domain and validation errors must be intercepted by the `GlobalExceptionHandler`, returning the agreed-upon standardized error JSON.
* **Architectural boundaries:** Package-by-feature encapsulation must be respected. No cross-repository injections (e.g., `TicketService` cannot directly access `ReservationRepository`).