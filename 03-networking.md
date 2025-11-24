# 3. Networking & APIs

## 3.1 Retrofit

- Type-safe HTTP client for Android.
- Works well with coroutines, RxJava, and JSON parsers (Gson/Moshi).

```kotlin
interface UserApi {
    @GET("users/{id}")
    suspend fun getUser(@Path("id") id: String): UserDto

    @GET("users")
    suspend fun getUsers(): List<UserDto>
}
```

Create Retrofit:

```kotlin
val retrofit = Retrofit.Builder()
    .baseUrl("https://api.example.com/")
    .addConverterFactory(MoshiConverterFactory.create())
    .build()

val userApi = retrofit.create(UserApi::class.java)
```

---

## 3.2 OkHttp

- Low-level HTTP client that Retrofit uses internally.
- Supports interceptors, caching, WebSockets.

```kotlin
val loggingInterceptor = HttpLoggingInterceptor().apply {
    level = HttpLoggingInterceptor.Level.BODY
}

val client = OkHttpClient.Builder()
    .addInterceptor(loggingInterceptor)
    .addInterceptor { chain ->
        val request = chain.request().newBuilder()
            .addHeader("Authorization", "Bearer token")
            .build()
        chain.proceed(request)
    }
    .build()
```

---

## 3.3 REST & GraphQL

### REST

- Resource-oriented: `/users`, `/posts/{id}`.
- Uses HTTP verbs: GET, POST, PUT, DELETE, PATCH.
- Cache-friendly via HTTP caching headers.

### GraphQL

- Single endpoint (e.g. `/graphql`).
- Client specifies shape of response via queries.
- Reduces over-fetching / under-fetching.

**Interview Angles**
- Pros/cons of REST vs GraphQL on mobile.
- How GraphQL can reduce number of API calls but add complexity on backend.

---

## 3.4 WebSockets & Real-Time Updates

- Full-duplex connection over a single TCP connection.
- Good for chat, live updates, collaborative apps.

OkHttp WebSocket example:

```kotlin
val request = Request.Builder()
    .url("wss://example.com/socket")
    .build()

val listener = object : WebSocketListener() {
    override fun onOpen(webSocket: WebSocket, response: Response) {
        webSocket.send("Hello")
    }
    override fun onMessage(webSocket: WebSocket, text: String) { /* ... */ }
    override fun onClosed(webSocket: WebSocket, code: Int, reason: String) { /* ... */ }
}

val webSocket = client.newWebSocket(request, listener)
```

**Key concerns:**
- Reconnection policy & exponential backoff.
- Heartbeats / pings to keep connection alive.
- Handling network changes.

---

## 3.5 SSL Pinning & Network Security

### SSL Pinning

- App checks server certificate or public key against known value.
- Prevents MITM even with compromised CAs.

Options:
- Pin certificate.
- Pin public key (more stable across cert renewals).

### Network Security Config

- XML defining allowed certificates, cleartext, etc.

```xml
<!-- res/xml/network_security_config.xml -->
<network-security-config>
    <domain-config cleartextTrafficPermitted="false">
        <domain includeSubdomains="true">api.example.com</domain>
    </domain-config>
</network-security-config>
```

**Interview Angles**
- When to use SSL pinning.
- Risks and maintenance costs (cert rotation).

---

## 3.6 Caching Strategies

Levels of caching:
- **HTTP caching** via OkHttp + cache headers.
- **Local DB** (Room) as offline cache.
- **In-memory** (LRU cache) for quick reuse.

Strategies:
- **Network-first**: always fetch new data; fallback to cache.
- **Cache-first (offline-first)**: read from DB; refresh from network in background.
- Time-based invalidation: e.g., consider data stale after X minutes.

Example: Repository with cache-first:

```kotlin
fun getUser(id: String): Flow<User> =
    dao.getUser(id).map { it.toDomain() }

suspend fun refreshUser(id: String) {
    val remote = api.getUser(id)
    dao.insert(remote.toEntity())
}
```

UI:
- Observes DB via Flow.
- Triggers `refreshUser()` on pull-to-refresh or first load.