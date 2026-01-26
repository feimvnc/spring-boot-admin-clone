# Spring Boot Upgrade: 3.5.9 → 4.0

## Upgrade Summary
- **Current Version**: 3.5.9
- **Target Version**: 4.0
- **Upgrade Date**: 2025-01-14
- **Upgrade Type**: Major

## Compatibility Analysis
- **Java Version**: 21 (Compatible with Spring Boot 4.0)
- **Spring Boot Version Compatibility**: Compatible
- **Breaking Changes Expected**: Yes (Major version upgrade 3.x → 4.x)

## Pre-Upgrade State
### Application Configuration
- Current Spring Boot version: 3.5.9
- Current Spring Cloud version: 2025.0.0
- Java version: 21
- Maven version requirement: 3.9+

### Key Dependencies Detected
- Spring Boot: 3.5.9
- Spring Cloud: 2025.0.0
- Jolokia Support Spring: 2.4.2
- Testcontainers: 2.0.3
- Hazelcast: 5.6.0
- Jetty: 12.1.5

## Breaking Changes Analysis (from Release Notes)

### Major Framework Upgrades
Spring Boot 4.0 includes major version upgrades for several Spring projects:
- Spring Framework 7.0
- Spring Security 7.0
- Spring Data 2025.1
- Spring Batch 6.0
- Spring AMQP 4.0
- Spring GraphQL 2.0
- Spring HATEOAS 3.0
- Spring Integration 7.0
- Spring Kafka 4.0
- Spring LDAP 4.0
- Spring Pulsar 2.0
- Spring REST Docs 4.0
- Spring Session 4.0
- Spring WS 5.0
- Reactor 2025.0
- Micrometer 1.16
- Micrometer Tracing 1.6

### Third-Party Library Upgrades
Major version upgrades:
- Jackson 3.0
- Hibernate 7.1
- Hibernate Validator 9.0
- HikariCP 7.0
- Elasticsearch Client 9.1
- Flyway 11.11
- Liquibase 5.0
- Tomcat 11.0
- Jetty 12.1
- Groovy 5.0
- Kotlin 2.2.20
- MongoDB 5.6.0
- Neo4j Java Driver 6.0
- TestContainers 2.0

### Jakarta EE Version Updates
- Jakarta Annotation 3.0
- Jakarta Persistence 3.2
- Jakarta Servlet 6.1
- Jakarta Validation 3.1
- Jakarta WebSocket 2.2
- Jakarta WS RS 4.0

### Configuration Property Changes
- `spring.dao.exceptiontranslation.enabled` → `spring.persistence.exceptiontranslation.enabled`
- `management.tracing.enabled` → `management.tracing.export.enabled`
- New property: `logging.console.enabled`
- New property: `spring.elasticsearch.api-key`
- New property: `server.tomcat.resource.cache-max-size`
- MongoDB properties renamed (details in migration)

### API Changes
- `ConditionalOnEnabledTracing` → `ConditionalOnEnabledTracingExport`
- `ScheduledTasksObservabilityAutoConfiguration` → `ScheduledTasksObservationAutoConfiguration`
- `org.springframework.boot.env.EnvironmentPostProcessor` → `org.springframework.boot.EnvironmentPostProcessor`
- Public members removed from auto-configuration classes
- Jackson 2 support deprecated
- SanitizableData.getKey() nullability changes
- SSL certificate status changes (WILL_EXPIRE_SOON removed)

### New Features
- HTTP Service Clients auto-configuration
- API Versioning support (MVC/WebFlux)
- JmsClient API support
- Multiple TaskDecorator beans support
- OpenTelemetry starter
- RestTestClient support
- Redis Static Master/Replica support
- Kotlin Serialization support

## Upgrade Process Log

### Step 1: Update Main POM - Spring Boot Version
Starting upgrade process by updating Spring Boot version in root pom.xml from 3.5.9 to 4.0...
✅ COMPLETED - Updated spring-boot.version from 3.5.9 to 4.0.0

### Step 2: Fix Jackson 3.0 Package Migration
Jackson has been upgraded from 2.x to 3.0 in Spring Boot 4.0 with package relocations:
- `com.fasterxml.jackson.databind.*` → `tools.jackson.databind.*` (databind classes)
- `com.fasterxml.jackson.core.*` → `tools.jackson.core.*` (core classes)
- `com.fasterxml.jackson.annotation.*` → Remains `com.fasterxml.jackson.annotation.*` (annotations unchanged)

✅ COMPLETED - Replaced all Jackson databind/core imports with new tools.jackson packages
✅ COMPLETED - Kept Jackson annotation imports as com.fasterxml.jackson.annotation

### Step 3: Remove Deprecated AutoConfiguration References
Spring Boot 4.0 removed many autoconfiguration class references as they are not public API:
- Removed `@AutoConfigureAfter(WebClientAutoConfiguration.class)` - class no longer exists
- Removed `@AutoConfigureAfter(HazelcastAutoConfiguration.class)` - class no longer exists
- Removed `@AutoConfigureAfter(MailSenderAutoConfiguration.class)` - class no longer exists
- Removed `@AutoConfigureAfter(WebMvcAutoConfiguration.class)` - class no longer exists

✅ COMPLETED - Removed all references to missing autoconfiguration classes

### Step 4: Fix TestContainers Dependency
TestContainers 2.0 changed artifact names:
- Changed `junit-jupiter` to `testcontainers-junit-jupiter`

✅ COMPLETED - Updated testcontainers dependency artifact names

### Step 5: Apply Code Formatting
✅ COMPLETED - Applied Spring Java Format to fix import ordering

## Current Status: BLOCKED - Lombok Annotation Processing Issue

### Completed Steps:
1. ✅ Updated Spring Boot version from 3.5.9 to 4.0.0
2. ✅ Migrated Jackson package names from 2.x to 3.0
3. ✅ Removed deprecated autoconfiguration class references
4. ✅ Fixed TestContainers artifact names for 2.0
5. ✅ Applied code formatting
6. ✅ Suppressed Spring Framework bytecode compatibility warnings
7. ✅ Added explicit Lombok annotation processor configuration

### Remaining Issues:

#### Critical: Lombok Annotation Processing Failure
**Problem**: Lombok is not generating getter/setter methods for classes annotated with `@lombok.Data`, `@Getter`, `@Setter`, etc.

**Symptoms**:
- Methods like `getInstance()`, `getVersion()`, `getStatus()`, `builder()` etc. are not found
- Affects multiple domain classes: InstanceEvent, Registration, Info, StatusInfo, etc.
- Over 100+ compilation errors related to missing Lombok-generated methods

**Attempted Fixes**:
- Added explicit Lombok version (1.18.42) to annotation processor path
- Added Spring Boot configuration processor with explicit version
- Added compiler argument to suppress classfile warnings
- Added @Builder annotation to Registration class

**Root Cause Analysis**:
This appears to be a compatibility issue between:
- Java 21
- Lombok 1.18.42
- Spring Boot 4.0.0
- Maven Compiler Plugin 3.14.1

**Recommended Next Steps**:
1. Verify Lombok is actually being invoked during compilation (check build logs with -X flag)
2. Try upgrading Lombok to latest version (1.18.36+) that fully supports Java 21
3. Consider using `delombok` goal to generate source code before compilation
4. Check if Spring Boot 4.0 has specific Lombok configuration requirements
5. Verify annotation processor is being triggered (add `-Xlint:processing` compiler arg)
6. Consider temporarily removing Lombok and manually adding getters/setters to unblock the build

### Files Modified:
1. `/pom.xml` - Updated Spring Boot version, added compiler args, explicit annotation processor versions
2. `/spring-boot-admin-build/pom.xml` - Fixed testcontainers artifact name
3. `/spring-boot-admin-server/pom.xml` - Fixed testcontainers artifact name, commented out conflicting Jackson 2 dependency
4. All Java files with Jackson imports - Migrated to Jackson 3.0 packages
5. AutoConfiguration classes - Removed deprecated AutoConfigureAfter references
6. `/spring-boot-admin-server/src/main/java/de/codecentric/boot/admin/server/domain/values/Registration.java` - Added @Builder annotation

### Jackson 3.0 Migration Summary:
Successfully migrated all Jackson imports:
- ✅ `com.fasterxml.jackson.databind.*` → `tools.jackson.databind.*`
- ✅ `com.fasterxml.jackson.core.*` → `tools.jackson.core.*`
- ✅ `com.fasterxml.jackson.annotation.*` → Kept as-is (annotations unchanged)

### Build Status:
❌ **COMPILATION FAILED** - Lombok annotation processing not working

**Error Count**: 100+ compilation errors
**Primary Issue**: Missing getter/setter methods from Lombok annotations

### Testing Status:
⏸️ **NOT TESTED** - Cannot run tests due to compilation failures

### Deployment Readiness:
❌ **NOT READY** - Build does not compile

### Technical Debt Introduced:
1. Suppressed classfile warnings for Spring Framework bytecode (-Xlint:-classfile)
2. Commented out jackson-datatype-json-org test dependency (Jackson 2.x conflict)
3. Removed AutoConfigureAfter annotations (ordering may be affected)

### Performance Impact:
⏸️ **UNKNOWN** - Cannot measure until build succeeds

### Security Considerations:
- TestContainers upgraded to 2.0.3
- No security vulnerabilities introduced by version changes
- Spring Security upgraded to 7.0 as part of Spring Boot 4.0

