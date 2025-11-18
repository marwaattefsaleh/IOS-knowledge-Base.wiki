<html><head></head><body><h1>Combine Framework – Detailed Wiki</h1>
<hr>
<h2>1. Introduction to Combine</h2>
<p>Combine is Apple’s reactive programming framework used to handle asynchronous events by combining event streams. It is heavily used with networking, timers, notifications, CoreData, SwiftUI bindings, and more.</p>
<hr>
<h2>2. Core Concepts Overview</h2>
<p>Combine is built on three main actors:</p>
<ul>
<li>
<p><strong>Publishers</strong> – Emit values over time.</p>
</li>
<li>
<p><strong>Operators</strong> – Transform, filter, combine, or manipulate emitted values.</p>
</li>
<li>
<p><strong>Subscribers</strong> – Receive and react to the final output.</p>
</li>
<li>
<p><strong>Subscriptions</strong> – The connection between a publisher and subscriber.</p>
</li>
<li>
<p><strong>Cancellables</strong> – Objects you store to cancel subscriptions.</p>
</li>
</ul>
<hr>
<h2>3. Publishers</h2>
<p>Publishers are the source of data. They emit sequences of values over time, either <strong>successfully</strong> or with a <strong>failure</strong>.</p>
<h3>Common Publishers</h3>
<ul>
<li>
<p><strong>Just</strong> – Emits one value and finishes.</p>
</li>
<li>
<p><strong>Future</strong> – Emits one value at a later time.</p>
</li>
<li>
<p><strong>PassthroughSubject</strong> – Emits values manually.</p>
</li>
<li>
<p><strong>CurrentValueSubject</strong> – Emits the current value + new values.</p>
</li>
<li>
<p><strong>Deferred</strong> – Creates the publisher only when subscribed.</p>
</li>
<li>
<p><strong>Timer.publish</strong> – Emits timer-based values.</p>
</li>
<li>
<p><strong>NotificationCenter.Publisher</strong> – Emits notifications.</p>
</li>
<li>
<p><strong>URLSession.DataTaskPublisher</strong> – Emits network responses.</p>
</li>
</ul>
<h3>Example</h3>
<pre><code class="language-swift">let publisher = [1, 2, 3].publisher
</code></pre>
<hr>
<h2>4. Subscribers</h2>
<p>A subscriber receives values from a publisher.</p>
<h3>Main Subscriber Types</h3>
<ul>
<li>
<p><strong>sink(receiveValue:)</strong> → Most common.</p>
</li>
<li>
<p><strong>sink(receiveCompletion:receiveValue:)</strong> → Handles completion.</p>
</li>
<li>
<p><strong>assign(to:on:)</strong> → Assigns output to a property.</p>
</li>
<li>
<p><strong>Custom Subscribers</strong> (conforming to <code inline="">Subscriber</code>).</p>
</li>
</ul>
<h3>Example</h3>
<pre><code class="language-swift">publisher
    .sink { value in
        print(value)
    }
</code></pre>
<hr>
<h2>5. Subscriptions</h2>
<p>When a publisher attaches to a subscriber, a <strong>Subscription</strong> is created.</p>
<p>Subscriptions:</p>
<ul>
<li>
<p>Control data flow.</p>
</li>
<li>
<p>Allow backpressure management.</p>
</li>
<li>
<p>Are stored using <code inline="">AnyCancellable</code>.</p>
</li>
</ul>
<h3>Example</h3>
<pre><code class="language-swift">var cancellable = publisher.sink { print($0) }
</code></pre>
<hr>
<h2>6. Cancellables</h2>
<p>These are used to cancel an active Combine subscription.</p>
<h3>Common Storage Pattern</h3>
<pre><code class="language-swift">class ViewModel {
    private var cancellables = Set&lt;AnyCancellable&gt;()

    func load() {
        publisher
            .sink { print($0) }
            .store(in: &amp;cancellables)
    }
}
</code></pre>
<hr>
<h2>7. Operators</h2>
<p>Operators transform values coming from publishers.<br>
There are <strong>over 50 operators</strong> categorized into groups.</p>
<h3>7.1 Transforming Operators</h3>
<ul>
<li>
<p><code inline="">map</code> – Transform values.</p>
</li>
<li>
<p><code inline="">tryMap</code> – Throw inside mapping.</p>
</li>
<li>
<p><code inline="">flatMap</code> – Turn values into other publishers.</p>
</li>
</ul>
<h3>7.2 Filtering Operators</h3>
<ul>
<li>
<p><code inline="">filter</code> – Remove values if condition fails.</p>
</li>
<li>
<p><code inline="">compactMap</code> – Remove nil + unwrap.</p>
</li>
<li>
<p><code inline="">removeDuplicates</code> – Skip repeated values.</p>
</li>
<li>
<p><code inline="">debounce</code> – Wait before emitting.</p>
</li>
<li>
<p><code inline="">throttle</code> – Emit at fixed intervals.</p>
</li>
</ul>
<h3>7.3 Combining Operators</h3>
<ul>
<li>
<p><code inline="">zip</code> – Combine pair of values.</p>
</li>
<li>
<p><code inline="">combineLatest</code> – Emit when any publisher emits.</p>
</li>
<li>
<p><code inline="">merge</code> – Combine streams.</p>
</li>
</ul>
<h3>7.4 Handling Errors</h3>
<ul>
<li>
<p><code inline="">catch</code> – Replace error.</p>
</li>
<li>
<p><code inline="">retry</code> – Try again.</p>
</li>
<li>
<p><code inline="">replaceError</code> – Emit fallback value.</p>
</li>
</ul>
<h3>7.5 Sequence Operators</h3>
<ul>
<li>
<p><code inline="">collect</code> – Collect values into an array.</p>
</li>
<li>
<p><code inline="">scan</code> – Accumulate values.</p>
</li>
</ul>
<h3>Example</h3>
<pre><code class="language-swift">publisher
    .map { $0 * 10 }
    .filter { $0 &gt; 10 }
    .sink { print($0) }
</code></pre>
<hr>
<h2>8. Subjects</h2>
<p>Subjects are special publishers that allow manual value emission.</p>
<h3>Types</h3>
<ul>
<li>
<p><strong>PassthroughSubject</strong> – Only new values.</p>
</li>
<li>
<p><strong>CurrentValueSubject</strong> – Stores &amp; emits latest value.</p>
</li>
</ul>
<h3>Example</h3>
<pre><code class="language-swift">let subject = PassthroughSubject&lt;String, Never&gt;()
subject.send("Hello")
</code></pre>
<hr>
<h2>9. Backpressure</h2>
<p>Combine supports a system where subscribers request the amount of data they can handle.</p>
<ul>
<li>
<p>Subscribers can request <strong>unlimited</strong> or <strong>specific</strong> values.</p>
</li>
<li>
<p>Prevents overwhelming slow consumers.</p>
</li>
</ul>
<hr>
<h2>10. Error Handling in Combine</h2>
<p>Three main patterns:</p>
<h3>1. Replace the error</h3>
<pre><code class="language-swift">publisher
    .replaceError(with: 0)
</code></pre>
<h3>2. Catch the error and switch publishers</h3>
<pre><code class="language-swift">publisher
    .catch { _ in Just(0) }
</code></pre>
<h3>3. Retry</h3>
<pre><code class="language-swift">publisher
    .retry(3)
</code></pre>
<hr>
<h2>11. Scheduling &amp; Threading</h2>
<p>Combine integrates with dispatch queues.</p>
<h3>Key operators</h3>
<ul>
<li>
<p><code inline="">subscribe(on:)</code> – Where work is done.</p>
</li>
<li>
<p><code inline="">receive(on:)</code> – Where values are delivered.</p>
</li>
</ul>
<p>Example:</p>
<pre><code class="language-swift">publisher
    .subscribe(on: backgroundQueue)
    .receive(on: RunLoop.main)
</code></pre>
<hr>
<h2>12. Combine with SwiftUI (Most Common Use Case)</h2>
<p>SwiftUI integrates deeply with Combine.</p>
<h3>Common Patterns</h3>
<ul>
<li>
<p>Using <code inline="">@Published</code> in ViewModel.</p>
</li>
<li>
<p>Using <code inline="">ObservableObject</code>.</p>
</li>
<li>
<p>Automatically updating UI when published values change.</p>
</li>
</ul>
<p>Example ViewModel:</p>
<pre><code class="language-swift">class MoviesViewModel: ObservableObject {
    @Published var movies: [Movie] = []
    private var cancellables = Set&lt;AnyCancellable&gt;()

    func loadMovies() {
        movieService.fetch()
            .receive(on: DispatchQueue.main)
            .assign(to: &amp;$movies)
    }
}
</code></pre>
<hr>
<h2>13. Memory Management</h2>
<ul>
<li>
<p>Combine retains subscriptions until cancelled.</p>
</li>
<li>
<p>Use <code inline="">store(in:)</code> to manage lifecycle.</p>
</li>
<li>
<p>Avoid retain cycles using <code inline="">[weak self]</code>.</p>
</li>
</ul>
<p>Example:</p>
<pre><code class="language-swift">publisher
    .sink { [weak self] value in
        self?.handle(value)
    }
    .store(in: &amp;cancellables)
</code></pre>
<hr>
<h2>14. Combine Patterns in iOS Architecture</h2>
<h3>Common Use Cases</h3>
<ul>
<li>
<p>Networking pipeline</p>
</li>
<li>
<p>Form validation</p>
</li>
<li>
<p>Search debounce</p>
</li>
<li>
<p>Real-time UI updates</p>
</li>
<li>
<p>API chaining with <code inline="">flatMap</code></p>
</li>
<li>
<p>Data transformation between layers</p>
</li>
</ul>
<hr>
<h2>15. Debugging Combine</h2>
<p>Use:</p>
<ul>
<li>
<p><code inline="">print()</code> operator</p>
</li>
<li>
<p><code inline="">handleEvents</code> for side effects</p>
</li>
<li>
<p>Xcode Combine Debugger (in newer versions)</p>
</li>
</ul>
<p>Example:</p>
<pre><code class="language-swift">publisher
    .handleEvents(receiveOutput: { print("Output: \($0)") })
</code></pre>
<hr>
<h2>16. When to Use Combine</h2>
<p>Use Combine when you need:</p>
<ul>
<li>
<p>Asynchronous pipelines</p>
</li>
<li>
<p>Data streams</p>
</li>
<li>
<p>Declarative transformations</p>
</li>
<li>
<p>Integration with SwiftUI</p>
</li>
<li>
<p>Reactive patterns in ViewModels</p>
</li>
</ul>
<p>Avoid when:</p>
<ul>
<li>
<p>Task-based async/await is simpler</p>
</li>
<li>
<p>You need easier debugging</p>
</li>
<li>
<p>The operation is one-time and doesn’t need streaming</p>
</li>
</ul>
<hr>
<h2>17. Combine vs Async/Await</h2>

Feature | Combine | async/await
-- | -- | --
Streams of values | ✔️ | ➖ (needs AsyncStream)
Declarative transformations | ✔️ | ➖
Simpler syntax | ➖ | ✔️
Integration with SwiftUI | ✔️ | Medium
Error handling | Complex | Simple


<hr>
<h2>18. Conclusion</h2>
<p>Combine is extremely powerful for building reactive, asynchronous pipelines especially when dealing with <strong>streams of values</strong>, <strong>UI bindings</strong>, <strong>network requests</strong>, and <strong>complex transformations</strong>.</p>
<p>If you need additional sections—diagrams, examples from your movie app, or advanced operators—just tell me!</p></body></html>