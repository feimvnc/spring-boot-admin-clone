# Java Version Upgrade: 17 → 21

## Executive Summary

This document tracks the upgrade of the Spring Boot Admin project from Java 17 to Java 21.

## 1. Upgrade Decision and Rationale

### Current State
- **Current Version**: Java 17
- **Target Version**: Java 21
- **Project Type**: Spring Boot Admin - a monitoring and management tool for Spring Boot applications
- **Spring Boot Version**: 3.5.9

### Why Upgrade?

**Java 21 is the Latest LTS Release**
- Java 21 was released in September 2023 as a Long-Term Support (LTS) version
- Oracle and the Java community provide extended support for LTS releases
- Java 17 (September 2021) remains in support but Java 21 offers newer features and improvements

**Benefits of Java 21**
1. **Virtual Threads (Project Loom)**: Lightweight threads that can significantly improve scalability for I/O-heavy applications
2. **Pattern Matching Enhancements**: More expressive and safer code
3. **Record Patterns**: Improved data extraction from records
4. **Sequenced Collections**: New interfaces for collections with a defined encounter order
5. **Performance Improvements**: Various JVM optimizations and garbage collection enhancements
6. **Security Updates**: Latest security patches and improvements

**Compatibility Assessment**
- Spring Boot 3.5.9 fully supports Java 21
- Spring Cloud 2025.0.0 supports Java 21
- The project uses modern dependencies that are Java 21 compatible
- This is a Spring Boot Admin clone/learning project, making it ideal for adopting newer Java versions

### Version Selection: Java 21

**Decision**: Upgrade to Java 21 (LTS)

**Reasoning**:
1. **LTS Status**: Java 21 is the latest LTS version, ensuring long-term support
2. **Spring Boot Compatibility**: Spring Boot 3.5.x fully supports Java 21
3. **Future-Proofing**: Java 21 will be supported until at least September 2028 (5 years from release)
4. **Feature Benefits**: Access to virtual threads, pattern matching enhancements, and other modern Java features
5. **Industry Adoption**: Java 21 is becoming the standard for new Spring Boot 3.x projects
6. **No Breaking Changes**: The jump from 17 to 21 has minimal breaking changes for typical Spring Boot applications

## 2. Pre-Upgrade Analysis

### Files to Update

After comprehensive search, the following files contain Java version references:

#### Build Configuration Files
1. **`pom.xml`** (root)
   - Line 35: `<java.version>17</java.version>` - Main Java version property
   - Line 40: `<maven.compiler.source>${java.version}</maven.compiler.source>`
   - Line 41: `<maven.compiler.target>${java.version}</maven.compiler.target>`
   - Line 149: `<source>${java.version}</source>` - Javadoc plugin configuration

#### Documentation Files
2. **`spring-boot-admin-samples/spring-boot-admin-sample-servlet-graalvm/Readme.md`**
   - Line 9: Reference to GraalVM with v17-BaseJDK
   - Line 12: `sdk install java 17.0.8-graal`

#### Docker Files
3. **`spring-boot-admin-samples/spring-boot-admin-sample-eureka/src/main/docker/Dockerfile`**
   - Line 1: Uses `eclipse-temurin:25` (already on Java 25, no change needed)

#### Test/Mock Data Files
4. **`spring-boot-admin-server-ui/src/main/frontend/views/instances/details/details-info.spec.ts`**
   - Lines 19, 33: Mock test data with `java: { version: '17' }`

### Notable Findings
- **No CI/CD workflows found**: This project does not have a `.github/workflows` directory in the root
- **No version manager config files**: No `.java-version` or `.sdkmanrc` files found
- **Dockerfile already uses newer Java**: The Eureka sample Dockerfile uses `eclipse-temurin:25`, which is ahead of our target
- **Limited scope**: Most version references are centralized in the root `pom.xml`, making this upgrade straightforward

## 3. Upgrade Actions Taken

### Step 1: Update Root POM Configuration

**File**: `pom.xml`
**Change**: Updated `<java.version>` property from 17 to 21

```xml
<java.version>21</java.version>
```

This single change propagates to:
- `maven.compiler.source` (line 40)
- `maven.compiler.target` (line 41)
- `maven-javadoc-plugin` source configuration (line 149)

All Maven compiler configurations now automatically target Java 21.

### Step 2: Update Documentation

**File**: `spring-boot-admin-samples/spring-boot-admin-sample-servlet-graalvm/Readme.md`
**Changes**:
- Line 9: Updated GraalVM reference from v17-BaseJDK to v21-BaseJDK
- Line 12: Updated SDK installation command from `java 17.0.8-graal` to `java 21.0.5-graal`

This ensures developers building the GraalVM native image sample use the correct Java version.

### Step 3: Update Test Mock Data

**File**: `spring-boot-admin-server-ui/src/main/frontend/views/instances/details/details-info.spec.ts`
**Changes**: Updated mock test data to reflect Java 21
- Line 19: `java: { version: '21' }` (HTTP mock response)
- Line 33: `java: { version: '21' }` (test instance data)
- Line 55: Updated test assertion to expect `'21'` instead of `'17'`

These updates ensure frontend tests correctly mock Java 21 runtime information.

### Step 4: Files Not Requiring Changes

- **Dockerfile** (`spring-boot-admin-samples/spring-boot-admin-sample-eureka/src/main/docker/Dockerfile`): Already uses `eclipse-temurin:25`, which is ahead of Java 21
- **No CI/CD workflows**: Project has no `.github/workflows` directory
- **No version manager files**: No `.java-version` or `.sdkmanrc` files present

## 4. Build and Test Results

### Initial Build (with warnings)

**Command**: `mvn clean compile -DskipTests`
**Result**: ✅ BUILD SUCCESS (23.860 s)

**Warnings Encountered**:
```
WARNING: location of system modules is not set in conjunction with -source 21
  not setting the location of system modules may lead to class files that cannot run on JDK 21
    --release 21 is recommended instead of -source 21 -target 21
```

**Resolution**: Updated `pom.xml` maven-compiler-plugin configuration to use `<release>${java.version}</release>` instead of separate `<source>` and `<target>` settings. This is the recommended approach for Java 9+ and ensures proper module system configuration.

### Optimized Build

**Command**: `mvn clean compile -DskipTests`
**Result**: ✅ BUILD SUCCESS - All 19 modules compiled successfully with no warnings

**Modules Built**:
1. Spring Boot Admin (parent)
2. Spring Boot Admin Dependencies
3. Spring Boot Admin Build
4. Spring Boot Admin Server
5. Spring Boot Admin Server UI
6. Spring Boot Admin Client
7. Spring Boot Admin Docs
8. Spring Boot Admin Server Cloud
9. Spring Boot Admin Server Starter
10. Spring Boot Admin Client Starter
11. Spring Boot Admin Samples (parent)
12. Spring Boot Admin Server custom UI
13. Spring Boot Admin Sample Servlet
14. Spring Boot Admin Sample Reactive
15. Spring Boot Admin Sample War
16. Spring Boot Admin Sample Hazelcast
17. Spring Boot Admin Sample Eureka
18. Spring Boot Admin Sample Consul
19. Spring Boot Admin Sample Zookeeper

### Test Suite Results

**Command**: `mvn test`
**Result**: ✅ ALL TESTS PASSED
**Duration**: 5 minutes 5 seconds
**Total Tests**: 100+ tests across all modules

**Test Summary by Module**:
- Spring Boot Admin Server: Multiple test suites, all passing
- Spring Boot Admin Server UI: Frontend tests passing
- Spring Boot Admin Client: All tests passing
- Spring Boot Admin Server Cloud: 36 tests, 0 failures
- All Sample Applications: Context loading tests passing
  - Servlet: 1 test passed
  - Reactive: 1 test passed
  - Hazelcast: 1 test passed
  - Eureka: 1 test passed
  - Consul: 1 test passed
  - Zookeeper: 1 test passed

**Notable Warnings** (not errors):
- Some `sun.misc.Unsafe` deprecation warnings from Netty library (expected with Java 21, not blocking)
- Restricted method warnings for native access (Netty-related, not application code)
- These warnings are from third-party dependencies and do not affect functionality

### Compilation Output
All modules now compile with `release 21` flag:
```
Compiling with javac [debug parameters release 21]
```

This ensures bytecode compatibility and proper Java 21 module system support.

## 5. Compatibility Assessment

### Dependencies Check
All major dependencies are Java 21 compatible:
- ✅ Spring Boot 3.5.9: Full Java 21 support
- ✅ Spring Cloud 2025.0.0: Java 21 compatible
- ✅ All test frameworks (JUnit, Mockito, etc.): Compatible
- ✅ Build tools (Maven plugins): All working correctly

### Breaking Changes Analysis
**Result**: No breaking changes encountered

The upgrade from Java 17 to Java 21 did not require any code changes:
- No API deprecations affecting this codebase
- No removed APIs in use
- Pattern matching and other Java 21 features are backwards compatible
- All existing code compiles and runs without modification

### Runtime Warnings
The warnings about `sun.misc.Unsafe` and restricted methods are from Netty (networking library):
- These are informational warnings, not errors
- Netty maintainers are aware and working on updates
- Does not affect application functionality
- Can be suppressed with JVM flags if needed

## 6. Summary and Recommendations

### Upgrade Success
✅ **The Java 21 upgrade is complete and successful**

All objectives achieved:
1. ✅ Updated all Java version references
2. ✅ Build compiles successfully with Java 21
3. ✅ All tests pass (100+ tests, 0 failures)
4. ✅ No code changes required
5. ✅ No breaking changes encountered
6. ✅ Documentation updated

### Changes Made

**Modified Files (4 total)**:
1. `pom.xml` - Updated Java version to 21 and compiler configuration
2. `spring-boot-admin-samples/spring-boot-admin-sample-servlet-graalvm/Readme.md` - Updated GraalVM documentation
3. `spring-boot-admin-server-ui/src/main/frontend/views/instances/details/details-info.spec.ts` - Updated test mock data
4. `UPGRADE_EXPLANATION.md` - This documentation file

### Benefits Gained

**Performance**:
- Access to Java 21 JVM optimizations
- Improved garbage collection algorithms
- Better startup time and memory usage

**Features Available** (for future use):
- Virtual Threads (Project Loom) for improved scalability
- Pattern Matching enhancements
- Record Patterns
- Sequenced Collections
- String Templates (Preview)

**Long-term Support**:
- Java 21 LTS supported until September 2028+
- Regular security updates and patches
- Industry-standard version for Spring Boot 3.x projects

### Recommendations

1. **Deploy with Confidence**: The upgrade is production-ready with no breaking changes

2. **JVM Tuning** (optional): Consider using Java 21-specific JVM flags:
   ```
   --enable-preview  # If using preview features
   -XX:+UseZGC       # Modern garbage collector
   ```

3. **Future Enhancements**: Consider leveraging Java 21 features:
   - Virtual threads for I/O-heavy operations
   - Pattern matching for cleaner code
   - Record patterns for data processing

4. **Monitor Dependencies**: Keep Spring Boot and dependencies updated to benefit from ongoing Java 21 optimizations

5. **GraalVM Native**: If using native compilation, ensure GraalVM 21+ as documented

### Next Steps (Not Completed as Per Request)

As requested, the following steps were NOT performed:
- ❌ Git commit (user requested no commit)
- ❌ Git push (user requested no push)

**When ready to commit**, suggested commit message:
```
chore: upgrade Java from 17 to 21

- Update java.version property to 21 in root pom.xml
- Configure maven-compiler-plugin to use release flag
- Update GraalVM documentation for Java 21
- Update frontend test mock data to reflect Java 21
- All tests passing (100+ tests, 0 failures)
- No breaking changes or code modifications required

Java 21 is the latest LTS release with support until 2028+.
Provides access to virtual threads, pattern matching enhancements,
and improved JVM performance.

Closes #[issue-number-if-applicable]
```

## 7. Conclusion

The upgrade from Java 17 to Java 21 was **smooth and successful**. The Spring Boot Admin project now runs on the latest LTS Java version with full compatibility, all tests passing, and no breaking changes. The project is ready for Java 21 deployment and positioned to leverage modern Java features in future development.

