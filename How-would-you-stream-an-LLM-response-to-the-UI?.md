
Streaming an LLM response means displaying the model's output incrementally as tokens or chunks arrive instead of waiting for the entire response to finish.

For an iOS application, I would use a streaming API such as Server-Sent Events (SSE), WebSockets, or an HTTP endpoint that exposes an `AsyncSequence`.

## 1. High-Level Flow

```text
User
  ↓
SwiftUI UI
  ↓
ViewModel
  ↓
Use Case
  ↓
LLM Repository
  ↓
Streaming Network Client
  ↓
LLM API
  ↓
Chunks / Tokens
  ↓
AsyncThrowingStream
  ↓
ViewModel updates state
  ↓
SwiftUI re-renders
```

Instead of waiting for:

```text
"Hello, how are you?"
```

the UI can receive:

```text
"Hello"
"Hello, how"
"Hello, how are"
"Hello, how are you?"
```

and render the response progressively.

## 2. Expose the Stream with `AsyncThrowingStream`

With modern Swift Concurrency, I would expose the LLM stream as an `AsyncThrowingStream`.

```swift
protocol LLMService {
    func streamResponse(
        prompt: String
    ) -> AsyncThrowingStream<String, Error>
}
```

The network layer receives chunks and yields them as they arrive:

```swift
final class LLMServiceImpl: LLMService {

    func streamResponse(
        prompt: String
    ) -> AsyncThrowingStream<String, Error> {

        AsyncThrowingStream { continuation in

            Task {
                do {
                    for try await chunk in networkStream(prompt: prompt) {
                        continuation.yield(chunk)
                    }

                    continuation.finish()

                } catch {
                    continuation.finish(throwing: error)
                }
            }
        }
    }

    private func networkStream(
        _ prompt: String
    ) -> AsyncThrowingStream<String, Error> {
        // Connect to the LLM streaming endpoint
        // and yield each received chunk.
        fatalError("Implementation depends on the API")
    }
}
```

## 3. Consume the Stream in the ViewModel

The ViewModel consumes the stream using `for try await` and appends each chunk to the current response.

```swift
@MainActor
final class ChatViewModel: ObservableObject {

    @Published private(set) var response = ""
    @Published private(set) var isGenerating = false
    @Published private(set) var errorMessage: String?

    private let llmService: LLMService
    private var streamingTask: Task<Void, Never>?

    init(llmService: LLMService) {
        self.llmService = llmService
    }

    func send(prompt: String) {
        streamingTask?.cancel()

        response = ""
        errorMessage = nil
        isGenerating = true

        streamingTask = Task {
            do {
                for try await chunk in llmService.streamResponse(prompt: prompt) {
                    try Task.checkCancellation()
                    response += chunk
                }

                isGenerating = false

            } catch is CancellationError {
                isGenerating = false

            } catch {
                isGenerating = false
                errorMessage = error.localizedDescription
            }
        }
    }

    func stopGenerating() {
        streamingTask?.cancel()
        streamingTask = nil
        isGenerating = false
    }
}
```

Because the ViewModel is isolated to `@MainActor`, the UI state is updated safely.

## 4. SwiftUI UI

SwiftUI observes the ViewModel's state.

```swift
struct ChatView: View {

    @StateObject private var viewModel: ChatViewModel

    var body: some View {
        VStack {
            ScrollView {
                Text(viewModel.response)
                    .frame(
                        maxWidth: .infinity,
                        alignment: .leading
                    )
            }

            if viewModel.isGenerating {
                ProgressView("Generating...")

                Button("Stop") {
                    viewModel.stopGenerating()
                }
            }
        }
    }
}
```

Every time a new chunk is appended to `response`, SwiftUI observes the state change and updates the UI.

## 5. Clean Architecture

In a production application, I would avoid putting networking directly inside the ViewModel.

A better structure is:

```text
Presentation
    │
    ▼
ChatViewModel
    │
    ▼
StreamLLMResponseUseCase
    │
    ▼
LLMRepository
    │
    ▼
LLMRepositoryImpl
    │
    ▼
StreamingNetworkClient
    │
    ▼
LLM Provider
```

The domain layer only knows about the abstraction:

```swift
protocol LLMRepository {
    func streamResponse(
        prompt: String
    ) -> AsyncThrowingStream<String, Error>
}
```

This keeps the ViewModel independent from the networking implementation.

The underlying implementation could use:

- `URLSession`
- Server-Sent Events
- WebSockets
- Alamofire
- A custom streaming HTTP client

The architecture does not need to change.

## 6. SSE Example

If the LLM provider uses Server-Sent Events, the server may send events similar to:

```text
data: {"token":"Hello"}

data: {"token":" world"}

data: {"token":"!"}

data: [DONE]
```

The network layer parses each event and yields only the content:

```swift
continuation.yield("Hello")
continuation.yield(" world")
continuation.yield("!")
```

The ViewModel then builds:

```text
Hello world!
```

incrementally.

## 7. Cancellation

Cancellation is important for a chat application.

For example, when the user taps **Stop Generating**:

```swift
func stopGenerating() {
    streamingTask?.cancel()
}
```

The cancellation should propagate through the layers so the underlying network request is also cancelled.

This avoids continuing to consume bandwidth and resources after the user has stopped generation.

## 8. Error Handling

A streaming request can fail after the model has already generated part of the response.

For example:

```text
User:
Explain Clean Architecture

LLM:
Clean Architecture separates...
                    ↓
              Network fails
```

The UI should preserve the partial response and show an appropriate error state rather than deleting the generated content.

```swift
do {
    for try await chunk in stream {
        response += chunk
    }
} catch {
    errorMessage = "Connection interrupted."
}
```

## 9. Performance Considerations

Appending every single token directly to an observable property can cause a very high number of UI updates.

For high-frequency streams, I would consider buffering chunks and updating the UI periodically.

For example:

```text
Network
   ↓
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

This reduces unnecessary rendering while keeping the response feeling real-time.

The exact strategy depends on the provider and the expected token rate.

## 10. Swift 6 Concurrency

With Swift 6, I would pay particular attention to:

- `Sendable`
- Actor isolation
- `@MainActor`
- Cancellation
- Crossing actor boundaries
- Avoiding shared mutable state

The network layer should not directly mutate UI state.

Instead:

```text
Network Actor / Task
        ↓
AsyncThrowingStream
        ↓
@MainActor ViewModel
        ↓
SwiftUI
```

This gives a clear concurrency boundary.

## 11. Production Considerations

For a production implementation, I would also handle:

- Authentication and API keys
- SSE parsing
- Network timeouts
- Retry policies
- Partial responses
- Cancellation
- Connection failures
- Malformed events
- Rate limits
- Token usage
- Conversation history
- Message IDs
- Streaming state
- Backpressure
- UI update throttling
- Swift 6 `Sendable` requirements
- Logging and observability

## 12. Interview Answer

A concise interview answer would be:

> I would use the LLM provider's streaming API, typically SSE or WebSockets, and expose the incoming chunks as an `AsyncThrowingStream`. The ViewModel consumes the stream with `for try await`, appends each chunk to the current response, and updates UI state on the `MainActor`. SwiftUI observes that state and renders the response incrementally. I would also handle cancellation, errors, partial responses, and UI update throttling so the experience remains responsive.

## Key Idea

The core architecture is:

```text
LLM API
   ↓
Streaming chunks
   ↓
AsyncThrowingStream
   ↓
ViewModel
   ↓
@MainActor state
   ↓
SwiftUI
```

**The key is not to wait for the complete LLM response. Consume the stream incrementally, update the ViewModel as chunks arrive, and let SwiftUI render the response progressively.**
