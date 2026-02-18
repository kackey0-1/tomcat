# tomcat Development Patterns

> Auto-generated skill from repository analysis

## Overview

Apache Tomcat is a Java-based web server and servlet container that implements several Java EE specifications. This skill covers the common development patterns for contributing to the Tomcat codebase, including SSL/TLS cipher management, OpenSSL integration, WebSocket functionality, HTTP/2 protocol implementation, and bug fixes. The repository follows established Apache project conventions with comprehensive changelog documentation.

## Coding Conventions

- **File Naming**: PascalCase for all Java classes (e.g., `OpenSSLCipherConfigurationParser.java`, `WsRemoteEndpointImplBase.java`)
- **Package Structure**: Follows `org.apache.tomcat.*` hierarchy with logical grouping by functionality
- **Import Style**: Mixed approach with standard Java imports
- **Export Style**: Mixed patterns following Java conventions
- **Commit Messages**: Freeform style, averaging 43 characters, focusing on clear, concise descriptions
- **Documentation**: All user-facing changes must be documented in `webapps/docs/changelog.xml`

## Workflows

### Cipher Alias Configuration
**Trigger:** When someone wants to modify SSL/TLS cipher suite support  
**Command:** `/cipher-alias`

1. Update `java/org/apache/tomcat/util/net/openssl/ciphers/OpenSSLCipherConfigurationParser.java` with new cipher logic
2. Add corresponding test cases in `test/org/apache/tomcat/util/net/openssl/ciphers/TestOpenSSLCipherConfigurationParser.java`
3. Document changes in `webapps/docs/changelog.xml` with appropriate version and category

```java
// Example cipher alias addition
private static final Map<String, String> CIPHER_ALIASES = new HashMap<>();
static {
    CIPHER_ALIASES.put("NEW_CIPHER_ALIAS", "ACTUAL_CIPHER_NAME");
}
```

### Bug Fix with Changelog
**Trigger:** When fixing a reported bug or issue  
**Command:** `/bug-fix`

1. Implement fix in relevant Java source files under `java/org/apache/**/*.java`
2. Update `webapps/docs/changelog.xml` with bug fix details including:
   - Version number
   - Subsection (e.g., Catalina, Coyote, Jasper)
   - Clear description of the fix

```xml
<!-- Example changelog entry -->
<fix>
  <bug>12345</bug>: Fix issue with [component] when [condition]. (author)
</fix>
```

### OpenSSL Engine Updates
**Trigger:** When updating OpenSSL integration or fixing SSL-related issues  
**Command:** `/openssl-update`

1. Update `java/org/apache/tomcat/util/net/openssl/OpenSSLEngine.java` with new functionality
2. If Panama implementation exists, update `java/org/apache/tomcat/util/net/openssl/panama/OpenSSLEngine.java` accordingly
3. Document changes in `webapps/docs/changelog.xml`
4. Ensure compatibility across different OpenSSL versions

### WebSocket Remote Endpoint Refactoring
**Trigger:** When modifying WebSocket message sending or endpoint behavior  
**Command:** `/websocket-endpoint`

1. Update `java/org/apache/tomcat/websocket/WsRemoteEndpointImplBase.java` with required changes
2. Test changes with various WebSocket scenarios
3. Document user-facing changes in `webapps/docs/changelog.xml`

```java
// Example WebSocket endpoint modification
protected void sendString(String text, boolean isLast) throws IOException {
    // Implementation with proper error handling
    if (text == null) {
        throw new IllegalArgumentException("Text cannot be null");
    }
    // ... rest of implementation
}
```

### HTTP/2 Protocol Enhancement
**Trigger:** When enhancing HTTP/2 functionality or fixing protocol issues  
**Command:** `/http2-feature`

1. Update `java/org/apache/coyote/http2/Http2Protocol.java` with new features or fixes
2. Update corresponding documentation in `webapps/docs/config/http2.xml`
3. Document changes in `webapps/docs/changelog.xml`
4. Ensure compliance with HTTP/2 specification (RFC 7540)

### Test Compatibility Fixes
**Trigger:** When tests need to handle different SSL implementations or Java versions  
**Command:** `/test-compatibility`

1. Update affected test files to handle library differences:
   - `test/org/apache/tomcat/security/TestSecurity2017Ocsp.java`
   - `test/org/apache/tomcat/util/net/ocsp/OcspBaseTest.java`
   - `test/org/apache/tomcat/util/net/TestSSLHostConfigCipher.java`
2. Add compatibility checks for different environments
3. Ensure tests pass on various Java versions and SSL library combinations

```java
// Example compatibility check
@Test
public void testSslFeature() {
    Assume.assumeTrue("Requires OpenSSL", TesterOpenSSL.IS_EXPECTED_VERSION);
    // Test implementation
}
```

## Testing Patterns

- **Test Files**: Follow pattern `Test*.java` and located in parallel `test/` directory structure
- **Base Classes**: Use base test classes like `OcspBaseTest` for shared functionality
- **Environment Assumptions**: Use JUnit `Assume` for environment-specific tests
- **SSL Testing**: Requires specific SSL library versions and configurations
- **Integration Testing**: Tests often require full Tomcat server startup

## Commands

| Command | Purpose |
|---------|---------|
| `/cipher-alias` | Add or remove SSL/TLS cipher alias support |
| `/bug-fix` | Fix bugs with proper changelog documentation |
| `/openssl-update` | Update OpenSSL engine implementation |
| `/websocket-endpoint` | Modify WebSocket remote endpoint functionality |
| `/http2-feature` | Enhance HTTP/2 protocol implementation |
| `/test-compatibility` | Fix test compatibility across environments |