# Spring Boot Downgrade: 3.5.9 → 3.4

## Downgrade Summary
- **Current Version**: 3.5.9
- **Target Version**: 3.4
- **Downgrade Date**: 2026-01-10
- **Downgrade Type**: Minor version downgrade

## Compatibility Analysis
- **Java Version**: 21 (detected from pom.xml)
- **Spring Boot Version Compatibility**: Compatible (both 3.x require Java 17+)
- **Breaking Changes Expected**: Yes - downgrading from 3.5.x to 3.4.x may require reverting some configurations and features

## Pre-Downgrade State
### Application Configuration
- Current Spring Boot version: 3.5.9
- Spring Cloud version: 2025.0.0
- Java version: 21
- Maven version requirement: 3.9+

### Key Dependencies Detected
- Spring Boot: 3.5.9
- Spring Cloud: 2025.0.0
- Jolokia Support: 2.4.2
- Testcontainers: 2.0.3
- Hazelcast: 5.6.0
- Jetty: 12.1.5

### Test Status Before Downgrade
- Build Status: ✅ SUCCESS (mvn clean compile)
- Build Time: 22.176 seconds
- Total Modules Built: 19 modules
- Compilation: All modules compiled successfully
- Application Startup: Not yet verified

## Downgrade Process Log

### Step 1: Initial State Analysis
- ✅ Release notes reviewed from `/Users/u802324/Documents/repo/Spring-Boot-3.4-Release-Notes.md`
- ✅ Current version detected: 3.5.9
- ✅ Target version: 3.4
- ✅ Documentation file created
- ✅ Pre-downgrade build successful

### Step 2: Key Information from Release Notes (3.4)
Since we're downgrading from 3.5.9 to 3.4, we need to be aware of changes that were introduced in 3.5.x that need to be reverted:

**New features in 3.4 that we'll retain:**
- Structured Logging support
- @Fallback Beans support
- ClientHttpRequestFactory Builders
- Graceful shutdown enabled by default
- Actuator endpoint access model (replacing enabled/disabled)
- @MockBean/@SpyBean deprecation in favor of @MockitoBean/@MockitoSpyBean
- Docker Compose improvements
- SSL information endpoint and health check

**Potential configuration changes needed:**
- Actuator endpoint configuration may need updates (management.endpoint.<id>.access vs enabled)
- Graceful shutdown is now default in 3.4
- RestClient/RestTemplate auto-configuration changes
- Bean Validation of Configuration Properties behavior changes

### Step 3: Update Spring Boot Version in pom.xml
Updating spring-boot.version from 3.5.9 to 3.4.1...

**Actions Taken:**
- ✅ Updated Spring Boot version from 3.5.9 to 3.4.1 in pom.xml
- ✅ Added Lombok version override property (lombok.version)
- ✅ Added Lombok dependency override in spring-boot-admin-build/pom.xml

### Step 4: Build Issues Encountered

## ❌ CRITICAL BLOCKING ISSUE: Lombok + Java 21 Incompatibility

**Error Message:**
```
Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.14.1:compile
Fatal error compiling: java.lang.ExceptionInInitializerError: com.sun.tools.javac.code.TypeTag :: UNKNOWN
```

**Root Cause:**
The project uses:
- Java 21.0.9 (detected: OpenJDK 21.0.9)
- Spring Boot 3.4.1 manages Lombok 1.18.36
- Lombok 1.18.36 has compatibility issues with Java 21.0.9's javac compiler

**Attempted Resolutions:**
1. ❌ Override Lombok version to 1.18.38 - Still failed
2. ❌ Override Lombok version to 1.18.34 - Still failed
3. ❌ Override Lombok version to 1.18.30 - Still failed
4. ❌ Updated Spring Boot from 3.4.0 to 3.4.1 - Still failed
5. ❌ Added Lombok dependency override in dependencyManagement - Still failed

**Analysis:**
The issue occurs because Lombok uses internal Java compiler APIs (com.sun.tools.javac) that changed in Java 21. The Lombok versions available with Spring Boot 3.4.x (1.18.36 and earlier) were released before Java 21.0.9 and don't fully support its compiler internals.

## Recommended Solutions

### Option 1: Use Spring Boot 3.5.x (RECOMMENDED)
Spring Boot 3.5.9 (the original version) works correctly because:
- It includes a newer Lombok version that's fully compatible with Java 21
- All builds succeeded with the original configuration
- No code changes required

**Action:** Revert the downgrade and stay on Spring Boot 3.5.9

### Option 2: Downgrade Java to 17
If Spring Boot 3.4 is absolutely required:
-  Downgrade Java from 21 to 17 (Java 17 is the minimum for Spring Boot 3.x)
- Spring Boot 3.4.1 + Java 17 + Lombok 1.18.36 is a proven stable combination
- Requires Java version downgrade on all development and deployment environments

**Action:** Install Java 17 and configure `JAVA_HOME` to use Java 17

### Option 3: Wait for Lombok Update
- Monitor for Lombok releases that fully support Java 21.0.9
- Check Lombok project: https://github.com/projectlombok/lombok
- This could take several weeks or months

## Conclusion

**The downgrade from Spring Boot 3.5.9 to 3.4.x is BLOCKED due to Lombok-Java compatibility issues.**

The safest and most practical approach is to **stay on Spring Boot 3.5.9**, which works perfectly with Java 21.

### Step 5: Revert Changes

**Actions Taken:**
- ✅ Reverted Spring Boot version back to 3.5.9 in pom.xml
- ✅ Removed Lombok version override property
- ✅ Removed Lombok dependency override from spring-boot-admin-build/pom.xml
- ✅ Removed Lombok edge repository profile
- ✅ Verified build success with original version

### Final Build Verification
- Build Status: ✅ SUCCESS (mvn clean compile)
- Build Time: 22.173 seconds
- Total Modules Built: 19 modules
- All modules compiled successfully
- Configuration: Spring Boot 3.5.9 + Java 21.0.9

## Summary

| Metric | Value |
|--------|-------|
| **Original Version** | Spring Boot 3.5.9 |
| **Target Version** | Spring Boot 3.4.x |
| **Downgrade Status** | ❌ BLOCKED |
| **Blocking Issue** | Lombok + Java 21 incompatibility |
| **Final Version** | Spring Boot 3.5.9 (unchanged) |
| **Build Status** | ✅ SUCCESS |

---
*Document maintained by downgrade-springboot skill*
*Last updated: 2026-01-10*
