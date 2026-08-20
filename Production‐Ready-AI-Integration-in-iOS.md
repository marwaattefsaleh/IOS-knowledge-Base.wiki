
This page describes how to design a robust AI/LLM integration in an iOS application, focusing on long-running requests, cancellation, streaming responses, unreliable AI output, caching, and API credential security.

---

## 1. Handling Long-Running AI Requests

AI requests can take longer than normal API requests, especially when generating long responses or processing complex prompts.

I would treat AI generation as an asynchronous operation and never block the UI thread.

### Approach

- Use Swift Concurrency with `async/await`.
- Use streaming for chat responses when supported.
- Show a clear generating/loading state.
- Apply request and connection timeouts.
- Allow the user to cancel generation.
- For operations that can take minutes or must continue after the app is closed, use a backend job-based architecture.

### Long-Running Job Architecture

```text
iOS App
   │
   ▼
POST /ai/jobs
   │
   ▼
Backend
   │
   ▼
AI Provider
   │
   ▼
Job ID
   │
   ├── Poll status
   │
   └── Receive updates
```

For normal conversational AI, I would generally prefer streaming instead of waiting for the entire response.

---

## 2. Handling Cancellation

Cancellation should be supported at both the UI and networking levels.

I would keep a reference to the current Swift `Task`:

```swift
private var generationTask: Task<Void, Never>?

func generate() {
    generationTask = Task {
        do {
            for try await chunk in stream {
                try Task.checkCancellation()
                response += chunk
            }
        } catch is CancellationError {
            // Expected cancellation.
        } catch {
            handle(error)
        }
    }
}

func cancel() {
    generationTask?.cancel()
    generationTask = nil
}
```

### Cancellation Flow

```text
User taps Stop
      ↓
Task.cancel()
      ↓
Cancellation propagates
      ↓
Network request cancelled
      ↓
Streaming stops
      ↓
UI returns to idle state
```

The cancellation should propagate to the networking layer whenever possible. Otherwise, the UI may stop displaying the response while the backend or AI provider continues processing the request.

---

## 3. Displaying Streaming Responses

For conversational AI, I would use the provider's streaming API, typically Server-Sent Events (SSE) or WebSockets.

The network layer can expose incoming chunks using `AsyncThrowingStream`.

```swift
protocol LLMService {
    func streamResponse(
        prompt: String
    ) -> AsyncThrowingStream<String, Error>
}
```

The ViewModel consumes the stream:

```swift
for try await chunk in llmService.streamResponse(prompt: prompt) {
    response += chunk
}
```

### Streaming Architecture

```text
LLM Provider
     ↓
Token / Chunk
     ↓
Streaming Network Client
     ↓
AsyncThrowingStream
     ↓
ViewModel
     ↓
@MainActor State
     ↓
SwiftUI
```

SwiftUI observes the state and renders the response progressively.

### UI Optimization

Updating the UI for every individual token may cause unnecessary rendering.

For high-frequency streams, I would buffer small chunks and update the UI periodically:

```text
Token
Token
Token
Token
  ↓
Buffer
  ↓
UI update every ~30–100 ms
  ↓
SwiftUI
```

This keeps the response feeling real-time while reducing unnecessary UI updates.

---

## 4. Handling Unreliable AI Responses

AI reliability needs to be handled at multiple levels.

### Network Reliability

I would implement:

- Request timeouts
- Connection timeout handling
- Retry policies
- Exponential backoff
- Rate-limit handling
- Server error handling
- Connection interruption handling

### AI Output Reliability

An LLM response should not automatically be treated as valid data.

For structured responses, I would:

1. Decode the response.
2. Validate required fields.
3. Validate business rules.
4. Reject malformed data.
5. Retry or fall back when appropriate.

```text
AI Response
     ↓
Decode
     ↓
Validate
     ↓
 ┌───────────────┐
 │ Valid?        │
 └───────────────┘
    ↓        ↓
   Yes       No
    ↓        ↓
 Use it   Retry / Fallback / Error
```

### Retryable vs Non-Retryable Errors

| Error | Action |
|---|---|
| Network timeout | Retry |
| HTTP 429 | Retry with backoff |
| HTTP 500 | Retry |
| Connection interruption | Retry if appropriate |
| HTTP 400 | Usually don't retry |
| Authentication failure | Refresh credentials / re-authenticate |
| Invalid AI output | Validate and potentially retry |

I would also avoid blindly retrying every failure because this can increase latency, cost, and duplicate requests.

---

## 5. Caching AI Responses

Caching can reduce latency, API costs, and unnecessary duplicate requests.

The general flow would be:

```text
Request
   ↓
Generate Cache Key
   ↓
Check Cache
   ↓
 ┌───────────────┐
 │ Cache Hit?    │
 └───────────────┘
    ↓        ↓
   Yes       No
    ↓        ↓
Return     Call AI
Cache        ↓
           Store
             ↓
          Return
```

### Cache Key

The cache key should consider the inputs that can affect the response.

For example:

```text
SHA256(
    prompt +
    model +
    temperature +
    relevant parameters
)
```

### Possible Cache Layers

```text
Memory Cache
     ↓
Disk Cache
     ↓
Backend Cache
     ↓
AI Provider
```

Depending on the use case, I could use:

- In-memory cache for short-lived responses.
- SwiftData/Core Data for persisted structured data.
- Backend caching for shared results.
- HTTP caching where appropriate.

### Cache Invalidation

I would define:

- TTL (time-to-live).
- Maximum cache size.
- Invalidation rules.
- Versioning when prompts or AI models change.

I would also avoid caching sensitive or highly user-specific AI responses unless there is a clear security and privacy requirement.

---

## 6. Protecting API Credentials

The most important rule is:

> **Never ship a secret LLM provider API key inside the iOS application.**

Anything embedded in an iOS binary should be considered potentially extractable.

Instead, I would use a backend as a secure proxy.

### Secure Architecture

```text
┌──────────────┐
│   iOS App    │
└──────┬───────┘
       │
       │ Authenticated Request
       ▼
┌──────────────┐
│   Backend    │
│              │
│ Secure       │
│ Provider Key │
└──────┬───────┘
       │
       │ Secret API Key
       ▼
┌──────────────┐
│ LLM Provider │
└──────────────┘
```

The backend is responsible for:

- Storing the provider API key securely.
- Authenticating users.
- Authorizing AI requests.
- Applying rate limits.
- Controlling model access.
- Monitoring usage and costs.
- Calling the LLM provider.

### iOS Credential Storage

For credentials that legitimately belong on the device, I would use the Keychain rather than `UserDefaults`.

I would also:

- Never hard-code secrets.
- Never commit secrets to Git.
- Never log authentication tokens.
- Use short-lived access tokens where possible.
- Use refresh tokens when appropriate.
- Protect CI/CD secrets using the CI provider's secret management.

---

## 7. Recommended Production Architecture

Putting everything together:

```text
                         ┌─────────────────┐
                         │   SwiftUI UI    │
                         └────────┬────────┘
                                  │
                                  ▼
                         ┌─────────────────┐
                         │   ViewModel     │
                         │   @MainActor    │
                         └────────┬────────┘
                                  │
                                  ▼
                         ┌─────────────────┐
                         │    Use Case     │
                         └────────┬────────┘
                                  │
                                  ▼
                         ┌─────────────────┐
                         │ LLM Repository  │
                         └────────┬────────┘
                                  │
                                  ▼
                         ┌─────────────────┐
                         │ Network Client  │
                         │ SSE / WebSocket │
                         └────────┬────────┘
                                  │
                                  ▼
                         ┌─────────────────┐
                         │    Backend      │
                         └────────┬────────┘
                                  │
                                  ▼
                         ┌─────────────────┐
                         │  LLM Provider   │
                         └─────────────────┘
```

The architecture provides clear separation between:

- UI state.
- Business logic.
- AI abstraction.
- Networking.
- Authentication.
- Provider credentials.

---

## 8. Interview Answer

A concise interview answer would be:

> I would design AI requests as asynchronous and cancellable operations using Swift Concurrency. For long-running chat requests, I would use the provider's streaming API, such as SSE or WebSockets, and expose the chunks through `AsyncThrowingStream`. The ViewModel consumes the stream and updates UI state on the `MainActor`, allowing SwiftUI to render the response progressively.
>
> I would support cancellation using Swift `Task` cancellation and propagate it to the networking layer. For reliability, I would distinguish retryable network/provider errors from invalid requests and validate AI-generated structured responses before using them. I would cache appropriate responses using a deterministic cache key and TTL, while avoiding caching sensitive data. Finally, I would never expose the provider's secret API key in the iOS app; I would route requests through a secure backend and keep provider credentials server-side.

---

## Key Principles

```text
Long-running requests
        ↓
Async/Await + Streaming

Cancellation
        ↓
Task Cancellation + Network Cancellation

Streaming UI
        ↓
SSE/WebSocket + AsyncThrowingStream

Unreliable responses
        ↓
Retry + Validation + Fallback

Caching
        ↓
Cache Key + TTL + Invalidation

API Security
        ↓
Backend Proxy + Server-side Secrets
```

**The goal is to make AI integration responsive, cancellable, reliable, cost-efficient, and secure rather than treating the LLM as a simple synchronous API call.**
