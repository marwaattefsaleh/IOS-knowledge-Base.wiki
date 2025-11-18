<html><head></head><body><h1>Operation &amp; OperationQueue – Detailed iOS Knowledge Base Wiki</h1>
<p>A complete guide on <strong>Operation</strong>, <strong>OperationQueue</strong>, concurrency control, dependencies, cancellation, priorities, QoS, custom operations, and comparison with GCD.</p>
<hr>
<h1>1. <strong>What is Operation?</strong></h1>
<p><code inline="">Operation</code> (now <code inline="">Operation</code> in Swift) is a high-level abstraction on top of GCD, designed for <strong>structured</strong>, <strong>controlled</strong>, and <strong>cancelable</strong> asynchronous work.</p>
<h3>Key benefits:</h3>
<ul>
<li>
<p>Supports <strong>operation dependencies</strong></p>
</li>
<li>
<p>Supports <strong>cancellation</strong> (GCD doesn’t)</p>
</li>
<li>
<p>Supports <strong>priorities</strong> &amp; <strong>Quality of Service (QoS)</strong></p>
</li>
<li>
<p>Can be <strong>reused</strong>, <strong>paused</strong>, <strong>resumed</strong></p>
</li>
<li>
<p>Thread-safe by design</p>
</li>
</ul>
<hr>
<h1>2. <strong>What is OperationQueue?</strong></h1>
<p><code inline="">OperationQueue</code> schedules and manages multiple operations concurrently.</p>
<h3>Features:</h3>
<ul>
<li>
<p>Max concurrent operations</p>
</li>
<li>
<p>Cancel all operations</p>
</li>
<li>
<p>Add dependencies</p>
</li>
<li>
<p>Thread-safe</p>
</li>
<li>
<p>Uses GCD internally</p>
</li>
</ul>
<hr>
<h1>3. <strong>Types of Operations</strong></h1>
<h2><strong>1. BlockOperation</strong></h2>
<p>Simple operation with a closure.</p>
<pre><code class="language-swift">let op = BlockOperation {
    print("Task running")
}
</code></pre>
<p>You can add multiple execution blocks:</p>
<pre><code class="language-swift">op.addExecutionBlock { ... }
</code></pre>
<p>All blocks can run <strong>in parallel</strong>.</p>
<h2><strong>2. Custom Operation</strong></h2>
<p>Subclass <code inline="">Operation</code> for advanced behaviors.</p>
<pre><code class="language-swift">class MyOperation: Operation {
    override func main() {
        if isCancelled { return }
        print("Running custom operation")
    }
}
</code></pre>
<hr>
<h1>4. <strong>Operation Lifecycle</strong></h1>
<p>Operations transition through states:</p>
<pre><code>isReady → isExecuting → isFinished
</code></pre>
<p>Optional:</p>
<pre><code>isCancelled
</code></pre>
<p>Custom subclasses must manually manage state if asynchronous.</p>
<hr>
<h1>5. <strong>Operation Dependencies</strong></h1>
<p>Operations can wait for other operations.</p>
<pre><code class="language-swift">let op1 = BlockOperation { print("Fetch data") }
let op2 = BlockOperation { print("Parse data") }

op2.addDependency(op1)
</code></pre>
<p>Flow:</p>
<pre><code>Op1 → Op2 → Op3
</code></pre>
<p>Ensures correct execution order.</p>
<hr>
<h1>6. <strong>OperationQueue Usage</strong></h1>
<pre><code class="language-swift">let queue = OperationQueue()
queue.maxConcurrentOperationCount = 3

queue.addOperation(op)
</code></pre>
<h3>Useful APIs:</h3>
<pre><code class="language-swift">queue.cancelAllOperations()
queue.isSuspended = true
queue.addOperations([op1, op2], waitUntilFinished: false)
</code></pre>
<hr>
<h1>7. <strong>Max Concurrent Operation Count</strong></h1>
<p>Controls parallelism:</p>
<ul>
<li>
<p><code inline="">1</code> → serial queue</p>
</li>
<li>
<p><code inline="">&gt;1</code> → concurrent queue</p>
</li>
<li>
<p><code inline="">-1</code> → system decides</p>
</li>
</ul>
<hr>
<h1>8. <strong>Quality of Service (QoS)</strong></h1>
<p>QoS defines the priority of operations.</p>
<p>Levels:</p>
<ul>
<li>
<p><code inline="">.userInteractive</code></p>
</li>
<li>
<p><code inline="">.userInitiated</code></p>
</li>
<li>
<p><code inline="">.utility</code></p>
</li>
<li>
<p><code inline="">.background</code></p>
</li>
</ul>
<pre><code class="language-swift">op.qualityOfService = .userInitiated
</code></pre>
<hr>
<h1>9. <strong>Cancellation Support</strong></h1>
<p>Operations can be cancelled.</p>
<pre><code class="language-swift">op.cancel()
</code></pre>
<p>In custom operations:</p>
<pre><code class="language-swift">if isCancelled { return }
</code></pre>
<p><strong>Important:</strong> Cancellation is <strong>cooperative</strong>, not forced.</p>
<hr>
<h1>10. <strong>Asynchronous Operations</strong></h1>
<p>To create a true async operation, you must subclass <code inline="">Operation</code> and override state management.</p>
<p>Example skeleton:</p>
<pre><code class="language-swift">class AsyncOperation: Operation {
    private var _executing = false
    override var isExecuting: Bool { _executing }

    private var _finished = false
    override var isFinished: Bool { _finished }

    override var isAsynchronous: Bool { true }

    override func start() {
        if isCancelled { finish(); return }
        _executing = true
        main()
    }

    override func main() {
        // Perform async work
    }

    func finish() {
        _executing = false
        _finished = true
    }
}
</code></pre>
<hr>
<h1>11. <strong>Common Use Cases</strong></h1>
<h3><strong>1. Networking Pipelines</strong></h3>
<ul>
<li>
<p>Fetch → Parse → Save operations with dependencies</p>
</li>
</ul>
<h3><strong>2. Image Processing</strong></h3>
<ul>
<li>
<p>Parallel image downloads</p>
</li>
<li>
<p>Throttling using queue max concurrency</p>
</li>
</ul>
<h3><strong>3. Offline Sync Systems</strong></h3>
<ul>
<li>
<p>Retry logic</p>
</li>
<li>
<p>Pause/resume based on connectivity</p>
</li>
</ul>
<h3><strong>4. Heavy CPU Tasks</strong></h3>
<ul>
<li>
<p>Decoding</p>
</li>
<li>
<p>Machine learning preprocessing</p>
</li>
</ul>
<hr>
<h1>12. <strong>Operation vs GCD</strong></h1>

Feature | GCD | Operation
-- | -- | --
Dependencies | ❌ | ✅
Cancellation | ❌ | ✅
Priority/QoS | Medium | Strong
Pause/Resume | ❌ | ✅
Reusability | ❌ | ✅
Structured pipeline | ❌ | ✅
Thread safety | Manual | Automatic


<p>Use <strong>OperationQueue</strong> when you need control.<br>
Use <strong>GCD</strong> for lightweight async work.</p>
<hr>
<h1>13. <strong>When Should You Use Operation?</strong></h1>
<h3>Choose <strong>Operation</strong> when:</h3>
<ul>
<li>
<p>You need <strong>dependencies</strong> between asynchronous tasks</p>
</li>
<li>
<p>You want <strong>cancellation</strong> support</p>
</li>
<li>
<p>You need <strong>priority</strong> control</p>
</li>
<li>
<p>You’re building <strong>pipelines</strong> (download → parse → save)</p>
</li>
<li>
<p>You need <strong>pause/resume</strong> functionality</p>
</li>
</ul>
<h3>Choose <strong>GCD</strong> when:</h3>
<ul>
<li>
<p>Simple async execution</p>
</li>
<li>
<p>Fire-and-forget tasks</p>
</li>
<li>
<p>UI updates dispatched to main queue</p>
</li>
</ul>
<hr>
<h1>14. <strong>Combining Operation With Modern Swift</strong></h1>
<h3>With <strong>Combine</strong></h3>
<ul>
<li>
<p>Each operation can publish changes</p>
</li>
</ul>
<h3>With <strong>async/await</strong></h3>
<p>You can wrap async functions inside Operation.</p>
<pre><code class="language-swift">class AsyncWrapperOperation: Operation {
    override func main() {
        Task {
            let result = try await fetchMovies()
            print(result)
        }
    }
}
</code></pre>
<hr>
<h1>15. <strong>Examples of Operation Pipelines</strong></h1>
<h2><strong>Network → Parse → Cache</strong></h2>
<pre><code>FetchOperation → ParseOperation → SaveToDiskOperation
</code></pre>
<p>Add dependencies and add all to queue.</p>
<h2><strong>Example Code</strong></h2>
<pre><code class="language-swift">opParse.addDependency(opFetch)
opSave.addDependency(opParse)
queue.addOperations([opFetch, opParse, opSave], waitUntilFinished: false)
</code></pre>
<hr>
<h1>16. <strong>Best Practices</strong></h1>
<ul>
<li>
<p>Always check <code inline="">isCancelled</code></p>
</li>
<li>
<p>Use dependencies instead of callback chaining</p>
</li>
<li>
<p>Keep Operation small (SRP)</p>
</li>
<li>
<p>Prefer OperationQueue for pipelines</p>
</li>
<li>
<p>Avoid overriding <code inline="">start()</code> unless needed</p>
</li>
<li>
<p>Use asynchronous operation template for long tasks</p>
</li>
</ul>
<hr>
<p>If you want:</p>
<ul>
<li>
<p>diagrams</p>
</li>
<li>
<p>real-world examples from your movie app architecture</p>
</li>
<li>
<p>advanced async operations examples</p>
</li>
<li>
<p>performance comparisons with Swift concurrency</p>
</li>
</ul>
<p>Just tell me!</p></body></html>