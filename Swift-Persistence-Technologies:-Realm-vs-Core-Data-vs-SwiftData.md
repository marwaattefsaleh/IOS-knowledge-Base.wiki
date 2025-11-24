<html><head></head><body><h1>Swift Persistence Technologies: Realm vs Core Data vs SwiftData</h1>
<p>A detailed guide to understanding different data persistence solutions in iOS: what they are, when to use them, and the pros/cons of each.</p>
<hr>
<h1>1. Introduction</h1>
<p>When building an iOS app, choosing the right persistence layer is crucial. Apple’s ecosystem offers multiple solutions. The most common ones are:</p>
<ul>
<li>
<p><strong>Core Data</strong> – Apple's mature object graph + persistence framework.</p>
</li>
<li>
<p><strong>SwiftData</strong> – Apple’s new Swift-native persistence framework (iOS 17+).</p>
</li>
<li>
<p><strong>Realm</strong> – A third-party high-performance mobile database.</p>
</li>
</ul>
<p>Each technology has different use cases depending on app size, performance needs, complexity, and iOS deployment target.</p>
<hr>
<h1>2. What is Core Data?</h1>
<p>Core Data is Apple’s old but powerful framework for managing <strong>object graphs</strong>, persistence, validation, undo/redo, and more.</p>
<h2>Key Characteristics</h2>
<ul>
<li>
<p>Not a database (conceptually), but can <strong>persist data using SQLite</strong>.</p>
</li>
<li>
<p>Supports complex relationships.</p>
</li>
<li>
<p>Has built-in support for faulting, batching, memory management.</p>
</li>
<li>
<p>Works with large data sets.</p>
</li>
<li>
<p>Integrates with iCloud.</p>
</li>
</ul>
<h2>Pros</h2>
<ul>
<li>
<p>Very powerful for large models.</p>
</li>
<li>
<p>Mature and stable.</p>
</li>
<li>
<p>Built-in support in Xcode.</p>
</li>
<li>
<p>Works on iOS 12+.</p>
</li>
</ul>
<h2>Cons</h2>
<ul>
<li>
<p>Verbose API (unless using wrappers).</p>
</li>
<li>
<p>Harder to test.</p>
</li>
<li>
<p>Steep learning curve.</p>
</li>
<li>
<p>Complex concurrency model.</p>
</li>
</ul>
<h2>When to Use Core Data</h2>
<ul>
<li>
<p>You need to support <strong>older iOS versions (&lt; iOS 17)</strong>.</p>
</li>
<li>
<p>You need <strong>complex relationships</strong> (many-to-many, constraints, delete rules).</p>
</li>
<li>
<p>You need <strong>high performance with huge datasets</strong>.</p>
</li>
<li>
<p>You need features like <strong>undo/redo</strong>, <strong>faulting</strong>, or <strong>iCloud sync</strong>.</p>
</li>
</ul>
<hr>
<h1>3. What is SwiftData?</h1>
<p>SwiftData is Apple’s modern persistence framework introduced in <strong>iOS 17</strong>, built on top of Core Data but designed to be:</p>
<ul>
<li>
<p>Swift-first</p>
</li>
<li>
<p>Type-safe</p>
</li>
<li>
<p>Declarative</p>
</li>
<li>
<p>Much simpler</p>
</li>
</ul>
<p>It feels like SwiftUI for data persistence.</p>
<h2>Key Characteristics</h2>
<ul>
<li>
<p>Built on Core Data, but much simpler API.</p>
</li>
<li>
<p>Uses macros: <code inline="">@Model</code> for defining models.</p>
</li>
<li>
<p>Deep integration with SwiftUI.</p>
</li>
<li>
<p>Automatic schema generation from Swift types.</p>
</li>
<li>
<p>Better concurrency model.</p>
</li>
</ul>
<h2>Pros</h2>
<ul>
<li>
<p>Very easy to use.</p>
</li>
<li>
<p>Perfect for SwiftUI apps.</p>
</li>
<li>
<p>Modern concurrency (<code inline="">actor</code>, async/await) friendly.</p>
</li>
<li>
<p>Less boilerplate.</p>
</li>
<li>
<p>Data automatically updates UI.</p>
</li>
</ul>
<h2>Cons</h2>
<ul>
<li>
<p>Only works on <strong>iOS 17+</strong>.</p>
</li>
<li>
<p>Still new → evolving.</p>
</li>
<li>
<p>Missing some advanced Core Data features.</p>
</li>
</ul>
<h2>When to Use SwiftData</h2>
<ul>
<li>
<p>Building a <strong>new SwiftUI app</strong>.</p>
</li>
<li>
<p>Deployment target is <strong>iOS 17+</strong>.</p>
</li>
<li>
<p>You need simple to moderately complex persistence.</p>
</li>
<li>
<p>You don’t need the full flexibility of traditional Core Data.</p>
</li>
</ul>
<hr>
<h1>4. What is Realm?</h1>
<p>Realm is a third-party cross-platform mobile database designed to be <strong>fast, simple, and developer-friendly</strong>.</p>
<h2>Key Characteristics</h2>
<ul>
<li>
<p>No need for context, save() calls, or fetching.</p>
</li>
<li>
<p>Writes and reads are very fast.</p>
</li>
<li>
<p>Uses its own database engine (not SQLite).</p>
</li>
<li>
<p>Includes live objects and auto-updating queries.</p>
</li>
</ul>
<h2>Pros</h2>
<ul>
<li>
<p>Extremely easy to use.</p>
</li>
<li>
<p>Multiplatform (iOS, Android).</p>
</li>
<li>
<p>Very fast, especially with large data.</p>
</li>
<li>
<p>Good for real-time apps.</p>
</li>
<li>
<p>Zero-boilerplate.</p>
</li>
</ul>
<h2>Cons</h2>
<ul>
<li>
<p>Not native Apple tech.</p>
</li>
<li>
<p>Heavier binary size.</p>
</li>
<li>
<p>Requires third-party dependency.</p>
</li>
<li>
<p>Harder to migrate away from.</p>
</li>
</ul>
<h2>When to Use Realm</h2>
<ul>
<li>
<p>Data-heavy apps needing ultra performance.</p>
</li>
<li>
<p>Cross-platform apps (iOS + Android).</p>
</li>
<li>
<p>Apps that require <strong>real-time updates</strong> (chat, dashboards).</p>
</li>
<li>
<p>Apps with complex queries.</p>
</li>
<li>
<p>When you want easier development compared to Core Data.</p>
</li>
</ul>
<hr>
<h1>5. Comparison Table</h1>

Feature | Core Data | SwiftData | Realm
-- | -- | -- | --
iOS Version | iOS 12+ | iOS 17+ | iOS 11+
Performance | High | High | Very High
Ease of Use | Medium-Hard | Easy | Very Easy
SwiftUI Integration | Medium | Excellent | Good
Cross-platform | No | No | Yes
Schema Migration | Complex | Automatic | Easy
Best For | Large apps | SwiftUI apps | Real-time & cross-platform apps


<hr>
<h1>6. Common Use Case Scenarios</h1>
<h2><strong>A. Small SwiftUI App (Notes, Tasks, Personal App)</strong></h2>
<p>→ <strong>Use SwiftData</strong></p>
<ul>
<li>
<p>Easy</p>
</li>
<li>
<p>Less code</p>
</li>
<li>
<p>Auto UI updates</p>
</li>
</ul>
<h2><strong>B. Enterprise App with Large Data Models</strong></h2>
<p>→ <strong>Use Core Data</strong></p>
<ul>
<li>
<p>Battle-tested</p>
</li>
<li>
<p>Complex relationships</p>
</li>
<li>
<p>Faulting &amp; memory optimization</p>
</li>
</ul>
<h2><strong>C. Chat App, Dashboard, or Algorithm-heavy App</strong></h2>
<p>→ <strong>Use Realm</strong></p>
<ul>
<li>
<p>Real-time sync</p>
</li>
<li>
<p>Faster writes</p>
</li>
<li>
<p>Simpler concurrency</p>
</li>
</ul>
<h2><strong>D. Cross-platform App (iOS + Android)</strong></h2>
<p>→ <strong>Use Realm</strong></p>
<h2><strong>E. Supporting old iOS versions (&lt; 17)</strong></h2>
<p>→ <strong>Use Core Data or Realm</strong>, because SwiftData requires iOS 17.</p>
<hr>
<h1>7. Real Examples</h1>
<h2>Example 1: SwiftData Model</h2>
<pre><code class="language-swift">@Model
class TodoItem {
    var title: String
    var isDone: Bool
}
</code></pre>
<h2>Example 2: Core Data Entity</h2>
<pre><code class="language-swift">class Task: NSManagedObject {
    @NSManaged var title: String
    @NSManaged var isDone: Bool
}
</code></pre>
<h2>Example 3: Realm Model</h2>
<pre><code class="language-swift">class Task: Object {
    @Persisted var title: String
    @Persisted var isDone: Bool
}
</code></pre>
<hr>
<h1>8. Conclusion</h1>
<p>Choosing between Core Data, SwiftData, and Realm depends on:</p>
<ul>
<li>
<p>Deployment target</p>
</li>
<li>
<p>Performance requirements</p>
</li>
<li>
<p>App architecture (SwiftUI or UIKit)</p>
</li>
<li>
<p>Data model complexity</p>
</li>
<li>
<p>Whether you need cross-platform support</p>
</li>
</ul>
<h3>Best Rule of Thumb</h3>
<ul>
<li>
<p><strong>SwiftUI + iOS 17+ = SwiftData</strong></p>
</li>
<li>
<p><strong>Old deployment target or complex system = Core Data</strong></p>
</li>
<li>
<p><strong>High-performance or cross-platform = Realm</strong></p>
</li>
</ul>
<p>If you want, I can add:</p>
<ul>
<li>
<p>Migration strategies between these technologies</p>
</li>
<li>
<p>Advanced examples</p>
</li>
<li>
<p>Performance benchmark comparisons</p>
</li>
<li>
<p>When to mix them with cloud backends (Firebase, Supabase, etc.)</p>
</li>
</ul></body></html>

# Fetching in Realm vs SwiftData vs Core Data
Fetching data is one of the core operations in any persistent storage system.
Although Realm, SwiftData, and Core Data all allow you to fetch objects, the way they fetch data and manage memory, threading, and query execution is fundamentally different.

This guide explains how fetching works across all three systems in a clear and interview-ready format.

# Core Data — Fetching
**How Core Data Fetches Data**
- Uses NSFetchRequest to describe a SQL-like query.
- Predicates are converted into SQL WHERE clauses.
- Sorting is executed by SQLite unless using in-memory stores.
- Returns faults (lightweight object shells) until properties are accessed.
- Requires correct context confinement for thread safety.

🔹 Example
```
let request: NSFetchRequest<Experience> = Experience.fetchRequest()
request.predicate = NSPredicate(format: "isRecommended == true")
request.sortDescriptors = [NSSortDescriptor(key: "order", ascending: true)]

let results = try context.fetch(request)
```
## Key Characteristics
<img width="778" height="285" alt="Screenshot 2025-11-24 at 7 27 38 AM" src="https://github.com/user-attachments/assets/ed73ce43-3065-412b-b6f3-42549b411332" />

# Realm — Fetching
**How Realm Fetches Data**
- Uses Results<T> which is a lazy, auto-updating query.
- Realm does not fetch all objects into memory on query.
- Filtering happens inside the Realm C++ storage engine.
- Objects reflect database state in real time (live objects).

🔹 Example
```
let results = realm.objects(Experience.self)
    .filter("isRecommended == true AND likesNo > 10")
    .sorted(byKeyPath: "order")
```
🔹 Key Characteristics
<img width="657" height="318" alt="Screenshot 2025-11-24 at 7 30 40 AM" src="https://github.com/user-attachments/assets/a1f0b444-5928-44f6-a689-4ac0a1a63769" />

# SwiftData — Fetching
**How SwiftData Fetches Data**
- Uses FetchDescriptor (the modern replacement for NSFetchRequest).
- Uses a type-safe Swift Predicate DSL.
- Built on top of Core Data’s engine but with:
  - cleaner API
  - automatic context management
  - Works with @ModelActor for thread safety.

🔹 Example
```
let descriptor = FetchDescriptor<ExperienceModel>(
    predicate: #Predicate { $0.isRecommended == true },
    sortBy: [SortDescriptor(\.order)]
)

let results = try context.fetch(descriptor)
```
🔹 Key Characteristics
<img width="768" height="270" alt="Screenshot 2025-11-24 at 7 32 21 AM" src="https://github.com/user-attachments/assets/7636a0fe-90d5-4baf-88b7-87e6a5c6a56a" />

# Side-by-Side Comparison Table
<img width="798" height="513" alt="Screenshot 2025-11-24 at 7 32 30 AM" src="https://github.com/user-attachments/assets/15a08424-b1e7-4ca3-aab1-ea814fa18ada" />



