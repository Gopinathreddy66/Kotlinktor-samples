---
title: The Login class
---
This document explains the Login class in the Kweet application. It covers:

1. What Login is and its purpose.
2. The variables and functions related to Login and their roles.

# What is Login

Login in the Kweet application is a data class annotated with @Resource("/login") that represents the login resource path. It is used to handle login-related requests and responses by encapsulating the user ID and any error messages related to login attempts.

<SwmSnippet path="/kweet/src/main/kotlin/io/ktor/samples/kweet/KweetApplication.kt" line="105">

---

The function <SwmToken path="kweet/src/main/kotlin/io/ktor/samples/kweet/KweetApplication.kt" pos="105:4:4" line-data="fun Application.main() {">`main`</SwmToken> is the entry point of the application. It initializes the database, subscribes to the application stop event to close the database connection pool, and calls <SwmToken path="kweet/src/main/kotlin/io/ktor/samples/kweet/KweetApplication.kt" pos="114:1:1" line-data="    mainWithDependencies(dao)">`mainWithDependencies`</SwmToken> passing the DAO facade instance. This separation allows for modularity and easier testing.

```kotlin
fun Application.main() {
    // First, we initialize the database.
    dao.init()
    // Then, we subscribe to the stop event of the application, so we can also close the [ComboPooledDataSource] [pool].
    monitor.subscribe(ApplicationStopped) { pool.close() }
    // Now we call to a main with the dependencies as arguments.
    // Separating this function with its dependencies allows us to provide several modules with
    // the same code and different datasources living in the same application,
    // and to provide mocked instances for doing integration tests.
    mainWithDependencies(dao)
}
```

---

</SwmSnippet>

<SwmSnippet path="/kweet/src/main/kotlin/io/ktor/samples/kweet/KweetApplication.kt" line="121">

---

The function <SwmToken path="kweet/src/main/kotlin/io/ktor/samples/kweet/KweetApplication.kt" pos="121:4:4" line-data="fun Application.mainWithDependencies(dao: DAOFacade) {">`mainWithDependencies`</SwmToken> configures the Ktor application with various features such as headers, logging, conditional headers, partial content, resources, <SwmToken path="kweet/src/main/kotlin/io/ktor/samples/kweet/KweetApplication.kt" pos="134:17:17" line-data="    // Adds support to generate templated responses using FreeMarker.">`FreeMarker`</SwmToken> templates, and sessions. It also registers routing for different resources including login, using the DAO facade and a hash function for password hashing.

```kotlin
fun Application.mainWithDependencies(dao: DAOFacade) {
    // This adds the Date and Server headers to each response and would allow you to configure
    // additional headers served to each response.
    install(DefaultHeaders)
    // This uses the logger to log every call (request/response)
    install(CallLogging)
    // Automatic '304 Not Modified' Responses
    install(ConditionalHeaders)
    // Supports for Range, Accept-Range and Content-Range headers
    install(PartialContent)
    // Allows using classes annotated with @Resource to represent URLs.
    // They are typed, can be constructed to generate URLs, and can be used to register routes.
    install(Resources)
    // Adds support to generate templated responses using FreeMarker.
    // We configure it specifying the path inside the resources to use to get the template files.
    // You can use <!-- @ftlvariable --> to annotate types inside the templates
    // in a way that works with IntelliJ IDEA Ultimate.
    // You can check the `resources/templates/*.ftl` files for reference.
    install(FreeMarker) {
        templateLoader = ClassTemplateLoader(this::class.java.classLoader, "templates")
    }
    // Configure the session to be represented by a [KweetSession],
    // using the SESSION cookie to store it, and transforming it to be authenticated with the [hashKey].
    // it is sent in a plain text, but since it is authenticated can't be modified without knowing the secret [hashKey].
    install(Sessions) {
        cookie<KweetSession>("SESSION") {
            transform(SessionTransportTransformerMessageAuthentication(hashKey))
        }
    }

    // Provides a hash function to be used when registering the resources.
    val hashFunction = { s: String -> hash(s) }

    // Register all the routes available to the application.
    // They are split in several methods and files, so it can scale for larger
    // applications keeping a reasonable number of lines per file.
    routing {
        styles()
        index(dao)
        postNew(dao, hashFunction)
        delete(dao, hashFunction)
        userPage(dao)
        viewKweet(dao, hashFunction)

        login(dao, hashFunction)
        register(dao, hashFunction)
    }
}
```

---

</SwmSnippet>

<SwmSnippet path="/kweet/src/main/kotlin/io/ktor/samples/kweet/KweetApplication.kt" line="173">

---

The function <SwmToken path="kweet/src/main/kotlin/io/ktor/samples/kweet/KweetApplication.kt" pos="173:2:2" line-data="fun hash(password: String): String {">`hash`</SwmToken> generates a hashed string from a password using HMAC <SwmToken path="kweet/src/main/kotlin/io/ktor/samples/kweet/KweetApplication.kt" pos="89:5:5" line-data=" * HMac SHA1 key spec for the password hashing.">`SHA1`</SwmToken> with a secret key. This is used for securely hashing passwords in the login process.

```kotlin
fun hash(password: String): String {
    val hmac = Mac.getInstance("HmacSHA1")
    hmac.init(hmacKey)
    return hex(hmac.doFinal(password.toByteArray(Charsets.UTF_8)))
}
```

---

</SwmSnippet>

<SwmSnippet path="/kweet/src/main/kotlin/io/ktor/samples/kweet/KweetApplication.kt" line="183">

---

The suspend inline function <SwmToken path="kweet/src/main/kotlin/io/ktor/samples/kweet/KweetApplication.kt" pos="183:18:18" line-data="suspend inline fun &lt;reified T : Any&gt; ApplicationCall.redirect(resource: T) {">`redirect`</SwmToken> allows the application to respond with a relative redirect to a typed resource annotated with @Resource. This is useful for redirecting users after login or other actions.

```kotlin
suspend inline fun <reified T : Any> ApplicationCall.redirect(resource: T) {
    respondRedirect(application.href(resource))
}
```

---

</SwmSnippet>

<SwmSnippet path="/kweet/src/main/kotlin/io/ktor/samples/kweet/KweetApplication.kt" line="191">

---

The function <SwmToken path="kweet/src/main/kotlin/io/ktor/samples/kweet/KweetApplication.kt" pos="191:4:4" line-data="fun ApplicationCall.securityCode(date: Long, user: User, hashFunction: (String) -&gt; String) =">`securityCode`</SwmToken> generates a security token using a hash function, the current date, the user, and the HTTP referrer header. This token helps prevent CSRF attacks during login and other sensitive operations.

```kotlin
fun ApplicationCall.securityCode(date: Long, user: User, hashFunction: (String) -> String) =
    hashFunction("$date:${user.userId}:${request.host()}:${refererHost()}")
```

---

</SwmSnippet>

<SwmSnippet path="/kweet/src/main/kotlin/io/ktor/samples/kweet/KweetApplication.kt" line="199">

---

The function <SwmToken path="kweet/src/main/kotlin/io/ktor/samples/kweet/KweetApplication.kt" pos="199:4:4" line-data="fun ApplicationCall.verifyCode(date: Long, user: User, code: String, hashFunction: (String) -&gt; String) = securityCode(">`verifyCode`</SwmToken> checks if a security code generated by <SwmToken path="kweet/src/main/kotlin/io/ktor/samples/kweet/KweetApplication.kt" pos="199:38:38" line-data="fun ApplicationCall.verifyCode(date: Long, user: User, code: String, hashFunction: (String) -&gt; String) = securityCode(">`securityCode`</SwmToken> is valid for a given date and user. It ensures the code matches and is not older than two hours, providing protection against CSRF attacks.

```kotlin
fun ApplicationCall.verifyCode(date: Long, user: User, code: String, hashFunction: (String) -> String) = securityCode(
    date,
    user,
    hashFunction
) == code && (System.currentTimeMillis() - date).let { it > 0 && it < TimeUnit.MILLISECONDS.convert(2, TimeUnit.HOURS) }
```

---

</SwmSnippet>

<SwmSnippet path="/kweet/src/main/kotlin/io/ktor/samples/kweet/KweetApplication.kt" line="209">

---

The function <SwmToken path="kweet/src/main/kotlin/io/ktor/samples/kweet/KweetApplication.kt" pos="209:4:4" line-data="fun ApplicationCall.refererHost() = request.header(HttpHeaders.Referrer)?.let { URI.create(it).host }">`refererHost`</SwmToken> extracts the host from the HTTP Referrer header. This is used to verify the origin of requests to prevent CSRF attacks by ensuring requests come from trusted hosts.

```kotlin
fun ApplicationCall.refererHost() = request.header(HttpHeaders.Referrer)?.let { URI.create(it).host }
```

---

</SwmSnippet>

<SwmSnippet path="/kweet/src/main/kotlin/io/ktor/samples/kweet/KweetApplication.kt" line="221">

---

The function <SwmToken path="kweet/src/main/kotlin/io/ktor/samples/kweet/KweetApplication.kt" pos="221:4:4" line-data="internal fun userNameValid(userId: String) = userId.matches(userIdPattern)">`userNameValid`</SwmToken> validates that a user ID matches a specific pattern allowing letters, numbers, underscores, and dots. This ensures usernames conform to expected formats and helps prevent invalid or malicious input.

```kotlin
internal fun userNameValid(userId: String) = userId.matches(userIdPattern)
```

---

</SwmSnippet>

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBS290bGlua3Rvci1zYW1wbGVzJTNBJTNBR29waW5hdGhyZWRkeTY2" repo-name="Kotlinktor-samples"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
