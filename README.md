# spring-error-catalog

Centralized catalog of application errors for Spring Boot projects.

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

## Base roadmap

1. Add Spring Boot auto-configuration and property-driven catalog loading.
2. Add YAML/JSON catalog loaders with validation.
3. Add integration module with `spring-rest-error-handler`.
4. Publish starter documentation and migration guide.
