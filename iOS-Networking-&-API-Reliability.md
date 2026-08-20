
A practical guide to building reliable networking layers in iOS using `URLSession` or Alamofire, with patterns for authentication, retries, cancellation, pagination, caching, connectivity, and inconsistent API responses.

---

## 1. URLSession vs Alamofire?

### URLSession

`URLSession` is Apple's native networking API. It provides the fundamental building blocks for HTTP networking without requiring a third-party dependency.

```swift
let (data, response) = try await URLSession.shared.data(for: request)
```

### Alamofire

Alamofire is a third-party networking library built on top of `URLSession`. It provides abstractions that simplify common networking tasks.

```swift
AF.request(
    url,
    method: .get,
    parameters: parameters
)
.validate()
.responseDecodable(of: User.self) { response in
    // Handle response
}
```

### Comparison

| Feature | URLSession | Alamofire |
|---|---|---|
| Dependency | None | Third-party |
| HTTP requests | ✅ | ✅ |
| Async/Await | ✅ | ✅ |
| Request interceptors | Manual | Built-in abstractions |
| Authentication | Manual | `RequestInterceptor` |
| Retry handling | Manual | `RequestRetrier` / interceptor |
| Request validation | Manual | Built-in |
| Multipart | Manual | Simplified |
| Parameter encoding | Manual | Built-in |
| Learning curve | Higher | Lower |
| Control | Maximum | High |
| Project size | Lightweight | Additional dependency |

### When I would use each

I prefer **URLSession** when:

- The application has relatively simple networking requirements.
- I want to minimize dependencies.
- I need maximum control over the networking stack.
- The project already has a custom networking abstraction.

I prefer **Alamofire** when:

- The application has complex networking requirements.
- I need interceptors, authentication, retry logic, multipart uploads, and parameter encoding.
- I want to reduce networking boilerplate.
- The team already uses Alamofire consistently.

The important point is that Alamofire does not replace the underlying Apple networking stack; it provides a higher-level abstraction around `URLSession`.

---

# 2. How do you handle HTTP errors?

I separate **transport errors**, **HTTP errors**, and **decoding errors**.

### Transport errors

These occur when the request cannot successfully communicate with the server.

Examples:

- No internet connection
- DNS failure
- Timeout
- Connection lost
- TLS failure

### HTTP errors

The server responded, but with an unsuccessful status code.

Common examples:

```text
400 Bad Request
401 Unauthorized
403 Forbidden
404 Not Found
409 Conflict
429 Too Many Requests
500 Internal Server Error
503 Service Unavailable
```

I map these into application-specific errors instead of exposing `URLError` or `AFError` directly to the presentation layer.

```swift
enum NetworkError: Error {
    case invalidURL
    case noInternet
    case unauthorized
    case forbidden
    case notFound
    case validation(message: String)
    case rateLimited
    case serverError
    case decoding(Error)
    case unknown(Error)
}
```

The networking layer translates low-level errors:

```text
URLSession / Alamofire
        ↓
Error Mapper
        ↓
NetworkError
        ↓
Repository
        ↓
ViewModel
        ↓
UI
```

This keeps the UI independent of the networking framework.

---

# 3. How do you refresh an expired token?

For authenticated APIs, I normally use an **access token + refresh token** strategy.

```text
Access Token
    ↓
Short-lived
    ↓
Used for API requests

Refresh Token
    ↓
Longer-lived
    ↓
Used to obtain a new access token
```

When an API request returns `401 Unauthorized`:

```text
Request
   ↓
401
   ↓
Refresh Access Token
   ↓
Retry Original Request
```

A simplified flow:

```swift
func refreshToken() async throws -> Token {
    // Call refresh endpoint
}
```

The important part is preventing multiple refresh requests when several API calls fail at the same time.

---

# 4. What happens if multiple requests receive 401 simultaneously?

This is a common concurrency problem.

Suppose five requests are running:

```text
Request A → 401
Request B → 401
Request C → 401
Request D → 401
Request E → 401
```

I do **not** want five refresh-token requests.

Instead, I make token refresh a single-flight operation.

```text
        Request A ──┐
        Request B ──┤
        Request C ──┼──→ 401
        Request D ──┤
        Request E ──┘
                     ↓
              Single Refresh
                     ↓
              New Access Token
                     ↓
          Retry A, B, C, D, E
```

In Swift concurrency, an `actor` is a good fit:

```swift
actor AuthenticationManager {

    private var refreshTask: Task<Token, Error>?

    func refreshToken() async throws -> Token {
        if let refreshTask {
            return try await refreshTask.value
        }

        let task = Task {
            try await performRefresh()
        }

        refreshTask = task

        defer {
            refreshTask = nil
        }

        return try await task.value
    }
}
```

Now concurrent requests share the same refresh operation.

### Why an actor?

The actor protects mutable authentication state from data races and provides serialized access to the refresh state.

This is especially important with Swift concurrency and Swift 6's stricter concurrency checking.

---

# 5. How do you retry failed requests?

I don't retry every failure.

Retrying should be based on the type of error and whether the request is safe to repeat.

### Usually retryable

```text
Timeout
Temporary network failure
Connection lost
429 Too Many Requests
500 Internal Server Error
502 Bad Gateway
503 Service Unavailable
504 Gateway Timeout
```

### Usually not retryable

```text
400 Bad Request
401 Unauthorized
403 Forbidden
404 Not Found
422 Validation Error
```

Authentication is usually handled separately:

```text
401
 ↓
Refresh token
 ↓
Retry request once
```

For transient failures, I use **bounded exponential backoff**:

```text
Attempt 1 → immediate
Attempt 2 → 1 second
Attempt 3 → 2 seconds
Attempt 4 → 4 seconds
```

With jitter:

```text
delay = exponentialBackoff + randomJitter
```

This prevents many clients from retrying at exactly the same time.

I also enforce a maximum retry count to prevent infinite retry loops.

---

# 6. How do you cancel requests?

With Swift Concurrency, I prefer cooperative cancellation using `Task`.

```swift
let task = Task {
    try await service.fetchUsers()
}

task.cancel()
```

The networking layer should respect cancellation.

With `URLSession`:

```swift
let task = URLSession.shared.dataTask(with: request)
task.cancel()
```

With async/await, cancellation can propagate through the task hierarchy.

For example:

```swift
func loadData() async throws -> Data {
    try Task.checkCancellation()

    return try await service.fetchData()
}
```

Cancellation is especially important for:

- Search requests
- Infinite scrolling
- Screens that disappear
- User-triggered operations
- Image loading
- Long-running AI/streaming requests

For search, I may cancel the previous request when the query changes:

```text
"iph"
 ↓
Request 1

"iphon"
 ↓
Cancel Request 1
Start Request 2

"iphone"
 ↓
Cancel Request 2
Start Request 3
```

This avoids unnecessary network work and prevents stale responses from updating the UI.

---

# 7. How do you handle pagination?

I usually encapsulate pagination state in the repository or data source rather than allowing the ViewModel to manage networking details.

A typical API may return:

```json
{
    "items": [],
    "page": 1,
    "pageSize": 20,
    "totalPages": 10
}
```

The pagination state might look like:

```swift
struct PaginationState {
    var currentPage = 0
    var isLoading = false
    var hasMorePages = true
}
```

The flow is:

```text
Initial Load
    ↓
Page 1
    ↓
Append items
    ↓
User reaches bottom
    ↓
Page 2
    ↓
Append items
    ↓
Page 3
    ↓
...
```

I make sure to:

- Prevent duplicate requests.
- Track `isLoading`.
- Track `hasMorePages`.
- Append instead of replacing existing items.
- Handle refresh separately.
- Cancel unnecessary pagination requests.
- Avoid requesting the next page if the previous request is still running.

For SwiftUI, pagination can be triggered when the user approaches the end:

```swift
.onAppear {
    viewModel.loadNextPageIfNeeded(currentItem: item)
}
```

---

# 8. How do you cache API responses?

I use caching at multiple levels depending on the data.

### HTTP caching

For standard HTTP caching, `URLSession` can use:

```swift
URLCache
```

This allows HTTP responses to be cached according to server caching headers.

### In-memory cache

For frequently accessed data:

```swift
NSCache<NSString, NSData>
```

This is useful for short-lived caching during the application session.

### Persistent cache

For data that should survive application restarts, I may use:

- SwiftData
- Core Data
- Realm
- SQLite

For example:

```text
API
 ↓
Repository
 ├── Remote Data Source
 └── Local Data Source
          ↓
       SwiftData
```

A common offline-first strategy is:

```text
Read
 ↓
Local Cache
 ↓
Display immediately
 ↓
Fetch Remote
 ↓
Update Local Cache
 ↓
Update UI
```

This improves perceived performance and provides offline support.

---

# 9. How do you handle network connectivity?

I use `NWPathMonitor` to observe network availability.

```swift
let monitor = NWPathMonitor()
```

The connectivity state can be represented as:

```swift
enum NetworkStatus {
    case connected
    case disconnected
}
```

The architecture can look like:

```text
NWPathMonitor
      ↓
Connectivity Service
      ↓
Network State
      ↓
Repository / ViewModel
      ↓
UI
```

However, I don't treat connectivity status as a guarantee that an API request will succeed.

For example:

```text
NWPathMonitor → Connected
       ↓
Request
       ↓
Server unavailable
```

So the actual request still needs proper error handling.

For offline-first applications, I prefer:

```text
User
 ↓
Local Data
 ↓
Immediate UI

        +
        
Remote API
 ↓
Synchronize
 ↓
Update Local Data
```

When connectivity returns, the application can retry appropriate pending operations.

---

# 10. How do you decode inconsistent JSON?

Real APIs are not always perfectly consistent.

For example, an API might return:

```json
{
    "id": 10,
    "name": "John"
}
```

but sometimes:

```json
{
    "id": "10",
    "name": "John"
}
```

A strict model would fail:

```swift
struct User: Decodable {
    let id: Int
    let name: String
}
```

I handle this by using custom decoding when the API contract is inconsistent.

```swift
struct User: Decodable {
    let id: Int
    let name: String

    enum CodingKeys: String, CodingKey {
        case id
        case name
    }

    init(from decoder: Decoder) throws {
        let container = try decoder.container(keyedBy: CodingKeys.self)

        if let id = try? container.decode(Int.self, forKey: .id) {
            self.id = id
        } else {
            let idString = try container.decode(String.self, forKey: .id)
            self.id = Int(idString) ?? 0
        }

        self.name = try container.decode(String.self, forKey: .name)
    }
}
```

For larger projects, I prefer keeping this logic in DTOs rather than domain models.

```text
API JSON
   ↓
DTO
   ↓
Mapping
   ↓
Domain Model
   ↓
UI
```

This keeps API-specific inconsistencies isolated from the business layer.

Other techniques include:

- Custom `Decodable`
- Property wrappers
- Custom decoding strategies
- Flexible enum decoding
- Optional fields for genuinely optional data
- DTO-to-domain mapping

I avoid hiding serious backend contract problems with excessive fallback logic. If the API contract is supposed to be stable, inconsistent responses should also be reported and fixed at the backend level.

---

# Recommended Networking Architecture

For a production iOS application, I would structure the networking layer approximately like this:

```text
                    ┌──────────────────┐
                    │   ViewModel      │
                    └────────┬─────────┘
                             │
                    ┌────────▼─────────┐
                    │   Repository     │
                    └────────┬─────────┘
                             │
              ┌──────────────┴──────────────┐
              │                             │
      ┌───────▼────────┐            ┌───────▼────────┐
      │ Remote Source  │            │  Local Source  │
      └───────┬────────┘            └───────┬────────┘
              │                             │
      ┌───────▼────────┐            ┌───────▼────────┐
      │ Network Client │            │ SwiftData / DB │
      └───────┬────────┘            └────────────────┘
              │
      ┌───────▼────────┐
      │ Interceptors   │
      │                │
      │ Auth           │
      │ Retry          │
      │ Logging        │
      └───────┬────────┘
              │
      ┌───────▼────────┐
      │ URLSession /   │
      │ Alamofire      │
      └────────────────┘
```

### Key principles

1. **Keep networking independent from the UI.**
2. **Map framework-specific errors into application errors.**
3. **Centralize authentication handling.**
4. **Refresh a token only once when concurrent requests receive 401.**
5. **Use bounded retries with exponential backoff.**
6. **Support cooperative cancellation.**
7. **Keep pagination state controlled and predictable.**
8. **Use the appropriate cache for the data's lifetime.**
9. **Treat connectivity as a signal, not a guarantee.**
10. **Isolate inconsistent API responses inside DTOs.**
11. **Use actors to protect shared mutable authentication state.**
12. **Make the networking layer testable through protocols and dependency injection.**

---

## Interview Summary

A strong interview answer is not simply *"I use Alamofire."*

The important part is explaining **how the networking system behaves under failure and concurrency**:

```text
Request
  │
  ├── Success ───────────────→ Decode → Domain Model
  │
  ├── 401 ───────────────────→ Single Token Refresh → Retry Once
  │
  ├── Retryable Error ────────→ Backoff → Retry with Limit
  │
  ├── Non-Retryable Error ────→ Map to NetworkError
  │
  ├── Cancellation ───────────→ Stop Work
  │
  ├── Offline ────────────────→ Local Cache / Offline Strategy
  │
  └── Invalid JSON ───────────→ DTO Custom Decoding
```

The goal is a networking layer that is **reliable, testable, concurrency-safe, cancellable, and independent of the presentation layer**.