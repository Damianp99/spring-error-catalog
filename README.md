> [!WARNING]
> **Archived repository (read-only snapshot).** Active development, Spring Boot 3.5.16 releases, auto-configuration, CI, and the runnable demo now live in [Damianp99/spring-error-suite](https://github.com/Damianp99/spring-error-suite).

# spring-error-catalog

Centralized catalog of application errors for Spring Boot projects, part of [Spring Error Suite](https://github.com/Damianp99/spring-error-suite).

> **Multi-module suite:** Active development, Spring Boot 3.5.16 alignment, Spring Boot auto-configuration, CI, and the runnable end-to-end demo live in [Damianp99/spring-error-suite](https://github.com/Damianp99/spring-error-suite).

## What it provides

- Stable `error_code` definitions
- HTTP status mapping per code
- Default message, severity, and retryability metadata
- In-memory implementation for fast lookup in handlers, clients, and observability layers

## Quick start

```java
MapBackedErrorCatalog catalog = MapBackedErrorCatalog.of(
        new ErrorCatalogEntry(
                "business.resource.not-found",
                HttpStatus.NOT_FOUND,
                "The requested resource was not found",
                ErrorSeverity.MEDIUM,
                false
        ),
        new ErrorCatalogEntry(
                "system.upstream-timeout",
                HttpStatus.GATEWAY_TIMEOUT,
                "Upstream service timeout",
                ErrorSeverity.HIGH,
                true
        )
);

ErrorCatalogEntry entry = catalog.getRequired("business.resource.not-found");
```

## Local installation

Artifacts are not yet published to Maven Central. To build and install the full suite locally:

```bash
git clone https://github.com/Damianp99/spring-error-suite.git
cd spring-error-suite
./mvnw -B -Dgpg.skip=true install
```

## Related modules in Spring Error Suite

- [spring-error-suite](https://github.com/Damianp99/spring-error-suite) — multi-module reactor (Spring Boot 3.5.16, Java 21, CI)
- `spring-rest-error-handler` — RFC 9457 `ProblemDetail` REST exception handler (in `spring-error-suite`)
- [spring-error-observability](https://github.com/Damianp99/spring-error-observability) — Micrometer + OpenTelemetry bridge
- `spring-error-demo` — runnable Spring Boot demo with Actuator metrics (in `spring-error-suite`)
