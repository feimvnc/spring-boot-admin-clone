# Spring Boot Upgrade: 3.5.9 → 4.0.0

## Upgrade Summary
- **Current Version**: 3.5.9 (detected from project)
- **Target Version**: 4.0.0
- **Upgrade Date**: 2026-01-10
- **Upgrade Type**: Major

## Compatibility Analysis
- **Java Version**: 21
- **Spring Boot Version Compatibility**: Compatible
- **Breaking Changes Expected**: Yes (major version change from 3.x to 4.x)

## Pre-Upgrade State
### Application Configuration
- Root pom.xml already shows Spring Boot 4.0.0
- Project: spring-boot-admin multi-module project
- Key dependencies detected:
  - Spring Boot 4.0.0
  - Spring Cloud 2025.0.0
  - Java 21

### Test Status Before Upgrade
- Build Status: FAIL
- Compilation errors due to package reorganizations in Spring Boot 4.0

## Breaking Changes Analysis

### Compilation Errors Encountered

Based on the build attempt, the following package reorganizations occurred in Spring Boot 4.0:

1. **ServerProperties** - moved from `org.springframework.boot.autoconfigure.web`
2. **WebFluxProperties** - moved from `org.springframework.boot.autoconfigure.web.reactive`
3. **DispatcherServletPath** - package `org.springframework.boot.autoconfigure.web.servlet` does not exist
4. **AutoConfiguration classes** - moved:
   - `RestClientAutoConfiguration`
   - `RestTemplateAutoConfiguration`
   - `WebClientAutoConfiguration`
   - `DispatcherServletAutoConfiguration`
5. **RestTemplateBuilder** - package changed
6. **ClientHttpRequestFactoryBuilder** - package changed

### Affected Files (Identified)
- spring-boot-admin-client/src/main/java/de/codecentric/boot/admin/client/registration/ReactiveApplicationFactory.java
- spring-boot-admin-client/src/main/java/de/codecentric/boot/admin/client/registration/ServletApplicationFactory.java
- spring-boot-admin-client/src/main/java/de/codecentric/boot/admin/client/config/SpringBootAdminClientAutoConfiguration.java
- spring-boot-admin-client/src/main/java/de/codecentric/boot/admin/client/config/SpringNativeClientAutoConfiguration.java

## Upgrade Process Log

### Step 1: Initial Build Test
- Executed: `mvn clean compile -DskipTests`
- Result: FAILED with package/class not found errors

### Step 2: Package Migration Research
- Researching new package locations for moved classes in Spring Boot 4.0

---
*Document maintained by upgrade process*
