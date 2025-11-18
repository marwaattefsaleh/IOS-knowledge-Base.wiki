<html><head></head><body><h1>Swift Concurrency – Async/Await Detailed Wiki</h1>
<p>A complete explanation of async/await in Swift, how it works under the hood, execution behavior, structured concurrency, actors, tasks, cancellation, and best practices.</p>
<hr>
<h1>1. <strong>What Is async/await?</strong></h1>
<p><code inline="">async/await</code> is Swift’s built-in syntax for writing asynchronous (non-blocking) code in a linear, readable way.</p>
<p>Instead of using callbacks or completion handlers:</p>
<pre><code class="language-swift">fetchMovies { result in ... }
</code></pre>
<p>You write:</p>
<pre><code class="language-swift">let movies = try await fetchMovies()
</code></pre>
<p>It behaves like synchronous code but doesn’t block the thread.</p>
<hr>
<h1>2. <strong>Why async/await?</strong></h1>
<ul>
<li>
<p>More readable</p>
</li>
<li>
<p>Avoid pyramid of doom</p>
</li>
<li>
<p>Better error handling (with <code inline="">try</code>)</p>
</li>
<li>
<p>Automatically works with Swift’s structured concurrency system</p>
</li>
<li>
<p>Helps avoid race conditions</p>
</li>
<li>
<p>Interacts with async sequences and actors</p>
</li>
</ul>
<hr>
<h1>3. <strong>How async/await Works Under the Hood</strong></h1>
<p>When a function marked as <code inline="">async</code> is awaited:</p>
<ol>
<li>
<p>The function may <strong>suspend</strong> at any <code inline="">await</code> point.</p>
</li>
<li>
<p>The current task yields execution.</p>
</li>
<li>
<p>When the awaited work finishes, Swift resumes the task.</p>
</li>
</ol>
<p><strong>Suspension ≠ Blocking Thread</strong><br>
This is key: no thread is blocked.</p>
<hr>
<h1>4. <strong>Marking a Function as async</strong></h1>
<pre><code class="language-swift">func loadUser() async -&gt; User { ... }
</code></pre>
<p>Add <code inline="">throws</code> if it can throw errors:</p>
<pre><code class="language-swift">func loadUser() async throws -&gt; User
</code></pre>
<hr>
<h1>5. <strong>Calling async functions</strong></h1>
<p>You must call from inside an <code inline="">async</code> context:</p>
<pre><code class="language-swift">let user = try await loadUser()
</code></pre>
<p>Calling async from sync:</p>
<pre><code class="language-swift">Task {
    let user = try await loadUser()
}
</code></pre>
<hr>
<h1>6. <strong>Structured Concurrency</strong></h1>
<p>Swift ensures tasks form a strict tree.</p>
<pre><code>Parent Task
 ├─ Child Task 1
 └─ Child Task 2
</code></pre>
<p>Child tasks are automatically awaited unless marked as detached.</p>
<hr>
<h1>7. <strong>Tasks</strong></h1>
<h3><strong>Creating a Task</strong></h3>
<pre><code class="language-swift">Task {
    try await loadData()
}
</code></pre>
<p>This runs concurrently with the caller.</p>
<h3><strong>Task Priority</strong></h3>
<pre><code class="language-swift">Task(priority: .high) { ... }
</code></pre>
<hr>
<h1>8. <strong>Task Groups: Parallel Async Work</strong></h1>
<p>Run multiple async functions in parallel without waiting for each one.</p>
<pre><code class="language-swift">try await withThrowingTaskGroup(of: Movie.self) { group in
    for id in ids {
        group.addTask { try await fetchMovie(id) }
    }

    for try await movie in group { print(movie) }
}
</code></pre>
<h3><strong>Benefit:</strong> fully parallel, not sequential.</h3>
<hr>
<h1>9. <strong>async let – Lightweight Parallelism</strong></h1>
<pre><code class="language-swift">async let movies = fetchMovies()
async let actors = fetchActors()

let (m, a) = try await (movies, actors)
</code></pre>
<h3>Both calls run <strong>in parallel</strong>.</h3>
<hr>
<h1>10. <strong>Detached Tasks</strong></h1>
<p>Runs outside the parent task hierarchy.</p>
<pre><code class="language-swift">let handle = Task.detached { ... }
</code></pre>
<p>Use rarely—no inherited priority, no parent cancellation.</p>
<hr>
<h1>11. <strong>Async Sequences</strong></h1>
<p>Asynchronous streams of values.</p>
<pre><code class="language-swift">for await value in stream {
    print(value)
}
</code></pre>
<p>Useful for networking events, WebSockets, sensors, Combine-like streams.</p>
<hr>
<h1>12. <strong>Cancellation</strong></h1>
<p>Every task can be cancelled.</p>
<p>Check for cancellation:</p>
<pre><code class="language-swift">try Task.checkCancellation()
</code></pre>
<p>Respond to cancellation:</p>
<pre><code class="language-swift">for i in 0..&lt;10_000 {
    if Task.isCancelled { return }
}
</code></pre>
<p>Cancelled tasks throw <code inline="">CancellationError</code>.</p>
<hr>
<h1>13. <strong>Error Handling with async/await</strong></h1>
<pre><code class="language-swift">func loadData() async throws -&gt; Data { ... }

Task {
    do {
        let data = try await loadData()
    } catch { print(error) }
}
</code></pre>
<hr>
<h1>14. <strong>Actors: Safe Concurrency</strong></h1>
<p>Actors guarantee thread safety.</p>
<pre><code class="language-swift">actor Counter {
    var value = 0
    func increment() { value += 1 }
}
</code></pre>
<p>Call from outside:</p>
<pre><code class="language-swift">await counter.increment()
</code></pre>
<hr>
<h1>15. <strong>MainActor</strong></h1>
<p>Ensures UI updates occur on the main thread.</p>
<pre><code class="language-swift">@MainActor
class MoviesViewModel: ObservableObject {
    @Published var movies = []
}
</code></pre>
<p>Async code can hop back to the main actor:</p>
<pre><code class="language-swift">await MainActor.run { self.state = .loaded }
</code></pre>
<hr>
<h1>16. <strong>Async/Await vs GCD</strong></h1>

Feature | GCD | async/await
-- | -- | --
Syntax | callbacks | straight-line code
Error handling | manual | built-in (try)
Cancellation | none | built-in
Structured concurrency | ❌ | ✅
Thread hops | manual | automatic


<p>async/await is <strong>modern Swift preferred</strong> for all async work.</p>
<hr>
<h1>17. <strong>Best Practices</strong></h1>
<ul>
<li>
<p>Prefer <code inline="">async let</code> for parallel subtasks.</p>
</li>
<li>
<p>Use <code inline="">TaskGroup</code> for dynamic parallelism.</p>
</li>
<li>
<p>Avoid <code inline="">Task.detached</code> unless needed.</p>
</li>
<li>
<p>Use <code inline="">actors</code> for shared mutable state.</p>
</li>
<li>
<p>Mark ViewModels with <code inline="">@MainActor</code>.</p>
</li>
<li>
<p>Break long async functions into smaller ones.</p>
</li>
<li>
<p>Always handle cancellation.</p>
</li>
</ul>
<hr>
<h1>18. <strong>Common Mistakes</strong></h1>
<p>❌ Calling async function from sync context without Task<br>
❌ Forgetting <code inline="">await</code> on actor method<br>
❌ Blocking with <code inline="">sleep()</code> instead of <code inline="">Task.sleep()</code><br>
❌ Using detached tasks accidentally<br>
❌ Ignoring cancellation</p>
<hr>
<p>If you want, I can add:</p>
<ul>
<li>
<p>diagrams</p>
</li>
<li>
<p>real examples from your movie app (repository + async networking)</p>
</li>
<li>
<p>bridging Combine → async/</p>
</li>
</ul></body></html>