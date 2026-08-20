
Integrating an AI API into an iOS application should be treated like integrating any other external service, but with additional considerations around **security, streaming, concurrency, cost, rate limiting, and user experience**.

The main goal is to keep the AI provider isolated from the UI and business logic.

---

# 1. Recommended Architecture

A clean architecture could look like:

```text
┌─────────────────┐
│   SwiftUI View  │
└────────┬────────┘
         ↓
┌─────────────────┐
│    ViewModel    │
└────────┬────────┘
         ↓
┌─────────────────┐
│    Use Case     │
└────────┬────────┘
         ↓
┌─────────────────┐
│  AIRepository   │
│    Protocol     │
└────────┬────────┘
         ↓
┌─────────────────┐
│    APIClient    │
└────────┬────────┘
         ↓
┌─────────────────┐
│     Backend     │
└────────┬────────┘
         ↓
┌─────────────────┐
│   AI Provider   │
└─────────────────┘
```

The iOS application should generally communicate with **your backend**, rather than directly exposing a production AI provider API key in the application.

---

# 2. Why Use a Backend?

A production mobile application should not store a provider's secret API key directly inside the iOS application.

Mobile applications can be reverse engineered, so embedding a long-lived secret in the binary can expose it.

Instead:

```text
❌ iOS App
      ↓
   AI Provider
      ↑
 API Key exposed
```

Prefer:

```text
✅ iOS App
      ↓
   Your Backend
      ↓
   AI Provider
```

The backend can securely manage:

- AI provider credentials
- Authentication
- Authorization
- Rate limiting
- Usage limits
- Cost controls
- Logging
- Business rules
- Request validation
- Provider switching

---

# 3. Define an Abstraction

The UI should not know how the AI API works.

Define a protocol:

```swift
protocol AIRepository {
    func generateResponse(
        for prompt: String
    ) async throws -> String
}
```

The ViewModel depends on the protocol:

```swift
final class ChatViewModel {

    private let aiRepository: AIRepository

    init(aiRepository: AIRepository) {
        self.aiRepository = aiRepository
    }

    func send(prompt: String) async {
        do {
            let response = try await aiRepository.generateResponse(
                for: prompt
            )

            // Update UI
        } catch {
            // Handle error
        }
    }
}
```

This provides:

- Dependency Injection
- Testability
- Separation of concerns
- Provider independence

---

# 4. API Client

The repository can use a dedicated API client.

```swift
protocol APIClient {
    func send<Request: Encodable, Response: Decodable>(
        _ request: Request
    ) async throws -> Response
}
```

Then:

```text
ViewModel
    ↓
UseCase
    ↓
AIRepository
    ↓
APIClient
    ↓
Backend
```

This keeps networking details out of the presentation layer.

---

# 5. Request / Response Models

Create dedicated models for the AI API.

Example:

```swift
struct AIRequest: Encodable {
    let prompt: String
}

struct AIResponse: Decodable {
    let response: String
}
```

Avoid passing raw dictionaries throughout the application.

Prefer strongly typed models:

```swift
let request = AIRequest(
    prompt: userMessage
)
```

---

# 6. Using `async/await`

For normal request/response AI interactions, Swift Concurrency is a good choice.

```swift
func generateResponse(
    for prompt: String
) async throws -> String {

    let request = AIRequest(prompt: prompt)

    let response: AIResponse = try await apiClient.send(request)

    return response.response
}
```

The ViewModel can then call:

```swift
Task {
    do {
        let response = try await aiRepository.generateResponse(
            for: prompt
        )

        // Update UI
    } catch {
        // Handle error
    }
}
```

---

# 7. Handling Loading State

The UI should clearly represent the request state.

For example:

```swift
enum AIRequestState {
    case idle
    case loading
    case success(String)
    case failure(Error)
}
```

The flow becomes:

```text
User sends prompt
       ↓
    Loading
       ↓
 ┌─────┴─────┐
 ↓           ↓
Success     Failure
 ↓           ↓
Response    Error
```

This prevents poor UX such as a button appearing unresponsive while the AI request is running.

---

# 8. Request Cancellation

AI requests can take time, especially when generating long responses.

The request should be cancellable.

```swift
private var requestTask: Task<Void, Never>?

func send(prompt: String) {

    requestTask?.cancel()

    requestTask = Task {
        do {
            let response = try await aiRepository.generateResponse(
                for: prompt
            )

            guard !Task.isCancelled else {
                return
            }

            // Update UI
        } catch {
            guard !Task.isCancelled else {
                return
            }

            // Handle error
        }
    }
}
```

When the user cancels:

```swift
requestTask?.cancel()
```

Cancellation is especially important for:

- Search
- Chat
- AI generation
- Streaming
- Long-running requests

---

# 9. Streaming AI Responses

For chat applications, waiting for the complete AI response can create a poor user experience.

Instead, the backend can stream the response progressively.

```text
User
 ↓
iOS
 ↓
Backend
 ↓
AI Model
 ↓
Token 1 ─────→ UI
Token 2 ─────→ UI
Token 3 ─────→ UI
Token 4 ─────→ UI
...
```

The user can see the response being generated in real time.

---

# 10. `AsyncStream`

A streaming API can be exposed through `AsyncStream` or `AsyncThrowingStream`.

Example:

```swift
func streamResponse(
    for prompt: String
) -> AsyncThrowingStream<String, Error>
```

The ViewModel can consume it:

```swift
let task = Task {
    do {
        for try await chunk in aiRepository.streamResponse(
            for: prompt
        ) {
            guard !Task.isCancelled else {
                return
            }

            // Append chunk to the current response
        }
    } catch {
        // Handle error
    }
}
```

This works naturally with Swift Concurrency.

---

# 11. Streaming Architecture

```text
┌──────────────┐
│   SwiftUI    │
└──────┬───────┘
       ↓
┌──────────────┐
│  ViewModel   │
└──────┬───────┘
       ↓
┌──────────────┐
│  Use Case    │
└──────┬───────┘
       ↓
┌──────────────┐
│ AIRepository │
└──────┬───────┘
       ↓
┌──────────────┐
│  API Client  │
└──────┬───────┘
       ↓
┌──────────────┐
│   Backend    │
└──────┬───────┘
       ↓
┌──────────────┐
│   AI Model   │
└──────┬───────┘
       │
       │ Stream
       ↓
┌──────────────┐
│ AsyncStream  │
└──────┬───────┘
       ↓
    ViewModel
       ↓
       UI
```

---

# 12. Error Handling

AI APIs can fail for many reasons.

Handle cases such as:

- No internet connection
- Request timeout
- HTTP errors
- Authentication failure
- Rate limiting
- Server errors
- Invalid response
- Content filtering
- Request cancellation

Example:

```swift
enum AIError: Error {
    case invalidRequest
    case unauthorized
    case rateLimited
    case serverError
    case invalidResponse
    case cancelled
}
```

The UI should show an appropriate user-friendly message instead of exposing raw server errors.

---

# 13. Retry Strategy

Not every error should be retried.

For example:

```text
401 Unauthorized
    ↓
Refresh authentication
    ↓
Retry request
```

For temporary server/network failures:

```text
Network Error
    ↓
Retry with backoff
    ↓
Retry
```

For invalid requests:

```text
400 Bad Request
    ↓
Don't retry
```

A retry strategy should consider:

- Maximum retry count
- Exponential backoff
- HTTP status code
- Request idempotency
- Network availability

---

# 14. Rate Limiting

AI APIs can be expensive and may have usage limits.

The backend should control:

```text
Requests per user
Requests per minute
Token usage
Daily limits
Cost limits
```

The mobile app should gracefully handle:

```text
429 Too Many Requests
```

For example:

```text
User
 ↓
Request
 ↓
Backend
 ↓
Rate Limit Check
 ↓
┌───────────────┐
│ Allowed?      │
└───────┬───────┘
        ↓
      Yes → AI
        │
       No
        ↓
   User-friendly
      error
```

---

# 15. Authentication

The AI request should normally be associated with the authenticated application user.

A common flow:

```text
Login
  ↓
Access Token
  ↓
iOS Keychain
  ↓
API Request
  ↓
Backend Authentication
  ↓
AI Request
```

The mobile app should not use the AI provider's secret key as its authentication mechanism.

---

# 16. Conversation History

For a chat-based AI application, you need to decide where conversation state lives.

Possible approaches:

### Client-side

```text
iOS
 ↓
Conversation History
```

Useful for temporary/local conversations.

### Server-side

```text
iOS
 ↓
Backend
 ↓
Database
 ↓
Conversation History
```

Useful when conversations need to:

- Persist across devices
- Be synchronized
- Be analyzed
- Be associated with an account

The architecture depends on the product requirements.

---

# 17. Caching

Caching can reduce:

- API calls
- Response time
- Cost

Potentially cache:

- Frequently requested data
- Previous conversations
- AI responses where appropriate

However, AI responses may depend on:

- User context
- Conversation history
- Model version
- Prompt
- Temperature/configuration

Therefore, caching should be carefully designed rather than blindly caching every response.

---

# 18. Security Considerations

Important considerations include:

### Never expose provider secrets

```text
❌ API Key inside iOS app
❌ API Key in source code
❌ API Key in Git
```

### Prefer

```text
iOS
 ↓
Authenticated Backend
 ↓
Secure Provider Credentials
 ↓
AI Provider
```

Also consider:

- HTTPS
- Keychain for user credentials/tokens
- Secure authentication
- Input validation
- Sensitive data handling
- Logging without exposing private information

---

# 19. Testing

Because the AI provider is external and responses can be non-deterministic, the application should not depend on real AI requests for most unit tests.

Use protocols and mocks.

```swift
final class MockAIRepository: AIRepository {

    var response = "Mock response"

    func generateResponse(
        for prompt: String
    ) async throws -> String {
        response
    }
}
```

Then:

```text
ViewModel
    ↓
AIRepository Protocol
    ↓
MockAIRepository
```

This allows deterministic tests.

Test scenarios such as:

```text
[ ] Successful response
[ ] API error
[ ] Network error
[ ] Timeout
[ ] Cancellation
[ ] Empty response
[ ] Rate limiting
[ ] Streaming response
```

---

# 20. Observability

For production AI features, monitor:

- Request success/failure rate
- Latency
- Cancellation rate
- Token usage
- Rate-limit errors
- Backend errors
- Crash rate
- User engagement

Avoid logging sensitive prompts, responses, or authentication information unless there is a clear and secure reason to do so.

---

# 21. Recommended Production Architecture

A production-ready architecture could look like:

```text
                         ┌───────────────┐
                         │   SwiftUI     │
                         └───────┬───────┘
                                 ↓
                         ┌───────────────┐
                         │   ViewModel   │
                         └───────┬───────┘
                                 ↓
                         ┌───────────────┐
                         │    UseCase    │
                         └───────┬───────┘
                                 ↓
                         ┌───────────────┐
                         │ AIRepository   │
                         └───────┬───────┘
                                 ↓
                         ┌───────────────┐
                         │   APIClient   │
                         └───────┬───────┘
                                 ↓
                         ┌───────────────┐
                         │   Backend     │
                         │               │
                         │ Auth          │
                         │ Rate Limit    │
                         │ Business      │
                         │ AI Credentials│
                         └───────┬───────┘
                                 ↓
                         ┌───────────────┐
                         │  AI Provider  │
                         └───────────────┘
```

---

# 22. Key Design Decisions

When integrating an AI API, consider:

| Concern | Approach |
|---|---|
| API Security | Keep provider secrets on backend |
| Architecture | Repository + Use Case abstraction |
| Async operations | Swift Concurrency |
| Streaming | `AsyncStream` / `AsyncThrowingStream` |
| Cancellation | `Task.cancel()` |
| Authentication | Backend authentication |
| Rate limiting | Backend |
| Retry | Exponential backoff where appropriate |
| Testing | Protocols + mocks |
| Caching | Only where appropriate |
| Observability | Metrics + secure logging |
| UI | Progressive response + clear loading/error states |

---

# 23. Interview Answer

> **"I would treat the AI service as an external dependency and isolate it behind an abstraction such as an `AIRepository`. The UI would communicate with a ViewModel and Use Case, which would depend on the repository rather than directly calling the AI provider.**
>
> **In production, I would normally route the request through our backend instead of putting the AI provider's secret API key inside the iOS application. The backend can handle authentication, authorization, rate limiting, usage limits, business rules, and secure provider credentials.**
>
> **For normal request/response operations, I would use Swift Concurrency with async/await and properly handle loading, errors, retries, timeouts, and cancellation. If the AI response is streamed, I would use a streaming mechanism and expose the chunks to the iOS layer using `AsyncStream` or another async sequence so the UI can display the response progressively.**
>
> **I would also make the AI layer protocol-based so it can be mocked in unit tests, and I would consider caching, observability, security, and conversation state depending on the product requirements."**

---

# Quick Interview Summary

```text
AI Integration
      ↓
Secure Backend
      ↓
AI Provider
      ↓
Repository Abstraction
      ↓
Use Case
      ↓
ViewModel
      ↓
SwiftUI
```

### Remember the Senior-level points

```text
Security
   +
Architecture
   +
Concurrency
   +
Streaming
   +
Cancellation
   +
Error Handling
   +
Testing
   +
Rate Limiting
   +
Observability
```

These are what turn a simple **"API integration"** into a production-ready iOS AI architecture.