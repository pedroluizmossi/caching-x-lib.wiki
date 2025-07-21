This page lists answers to common questions and solutions for problems you might encounter while using the Caching-X library.

### FAQ: My `@CacheX` method is not being cached. Why?

This is almost always due to a Spring AOP limitation called **self-invocation**. Spring AOP works by creating a proxy around your bean. Cacheable method calls must come from *outside* the object so they can be intercepted by the proxy.

**Incorrect (Self-Invocation):**
```java
@Service
public class MyService {

  @CacheX(key = "'data:' + #id")
  public String getData(String id) {
    // ... logic ...
  }
  
  public String processData(String id) {
    // ❌ WRONG: This is a direct method call within the same object.
    // The proxy is not involved, so caching will NOT be triggered.
    return this.getData(id); 
  }
}
```

**Correct (Call from another bean):**
To fix this, refactor the call into another bean.

```java
@Service
public class DataProcessor {
  
  private final DataService dataService;
  // ... constructor ...
  
  public String processData(String id) {
    // ✅ CORRECT: The call goes through the DataService proxy,
    // which triggers the caching logic.
    return dataService.getData(id);
  }
}

@Service
public class DataService {
  @CacheX(key = "'data:' + #id")
  public String getData(String id) {
    // ... logic ...
  }
}
```

Other reasons for AOP not working include:
-   The method is `private`, `final`, or `static`.
-   The class itself is `final`.

### FAQ: I'm getting a `ClassCastException` when retrieving a `List` from the cache.

This typically happens when using the programmatic `CacheService` without providing the correct generic type information. The Redis adapter, by default, deserializes JSON arrays into a `List<LinkedHashMap>`.

**Incorrect:**
```java
// ❌ WRONG: This will cause a ClassCastException.
List<User> users = cacheService.getOrLoad("key", List.class, ...); 
```

**Correct:**
You **must** use a `ParameterizedTypeReference` to preserve the generic type.

```java
// ✅ CORRECT: This provides the full List<User> type information.
var typeRef = new ParameterizedTypeReference<List<User>>() {};
List<User> users = cacheService.getOrLoad("key", typeRef, ...);
```
> See the [Type-Safe Generics](./2.2.2-Type-Safe-Generics-(ParameterizedTypeReference)) page for a full explanation.

### FAQ: How can I disable caching for my tests?

The easiest way is to use a Spring profile-specific property file. In `src/test/resources/application-test.properties` (or `.yml`), add the following property:

```properties
# This will completely disable the Caching-X auto-configuration.
caching.enabled=false
```Then, run your tests with the `@ActiveProfiles("test")` annotation.

### FAQ: How can I debug my SpEL key expressions?

If your keys are not being generated as expected, enable `DEBUG` logging for the `CacheXAspect`.

In `application.yml`:
```yaml
logging:
  level:
    com.pedromossi.caching.aspect.CacheXAspect: DEBUG
```

The logs will now show the exact key that was generated for each intercepted method call:
`DEBUG c.p.c.aspect.CacheXAspect : @CacheX GET operation for key: product:123-abc`

### FAQ: Should I use `expireAfterWrite` or `expireAfterAccess` for my L1 cache?

-   Use **`expireAfterWrite`** for data that becomes stale after a specific amount of time, regardless of how often it's accessed. This is the most common and predictable policy. (e.g., product prices that are updated every hour).
-   Use **`expireAfterAccess`** for data that should only remain in the cache as long as it's being actively used. This is useful for session-like data. (e.g., user-specific data that can be evicted if the user is inactive).