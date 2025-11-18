<html><head></head><body><h1>SwiftUI &amp; Scene Life Cycle – Detailed Wiki</h1>
<p>Comprehensive documentation for your <strong>iOS Knowledge Base</strong> covering SwiftUI view lifecycle, scene lifecycle, app lifecycle, state management, and when to use single vs multi‑scene apps.</p>
<hr>
<h1>1. Introduction to SwiftUI Lifecycle</h1>
<p>SwiftUI does <strong>not</strong> use the classic UIKit lifecycle (<code inline="">viewDidLoad</code>, <code inline="">viewWillAppear</code>, etc.). Instead, SwiftUI uses:</p>
<ul>
<li>
<p><strong>Declarative rendering</strong></p>
</li>
<li>
<p><strong>Value-based views</strong></p>
</li>
<li>
<p><strong>State-driven updates</strong></p>
</li>
</ul>
<p>Views in SwiftUI are <strong>lightweight structs</strong> that get re-created whenever their <strong>state changes</strong>.</p>
<hr>
<h1>2. SwiftUI View Lifecycle (How SwiftUI Builds Views)</h1>
<p>SwiftUI follows these steps:</p>
<h3><strong>1. Initializer runs</strong></h3>
<p>When a view is created.</p>
<h3><strong>2. <code inline="">body</code> is evaluated</strong></h3>
<p>Whenever:</p>
<ul>
<li>
<p>A <code inline="">@State</code> variable changes</p>
</li>
<li>
<p>A <code inline="">@Binding</code> changes</p>
</li>
<li>
<p>An <code inline="">@ObservedObject</code> publishes changes</p>
</li>
<li>
<p>Environment values change</p>
</li>
</ul>
<h3><strong>3. View diffing happens</strong></h3>
<p>SwiftUI compares the new view tree to the previous version.<br>
It updates only what changed.</p>
<h3><strong>4. Rendering</strong></h3>
<p>SwiftUI updates the screen.</p>
<hr>
<h2>2.1. When does the init() run?</h2>
<ul>
<li>
<p>Only when the view <strong>identity changes</strong>.</p>
</li>
<li>
<p>Identity is driven by:</p>
<ul>
<li>
<p>Parent view initialization</p>
</li>
<li>
<p>Different <code inline="">id</code> value</p>
</li>
<li>
<p>Navigation pushes</p>
</li>
<li>
<p>Sheet presentations</p>
</li>
</ul>
</li>
</ul>
<h3>Example</h3>
<pre><code class="language-swift">struct CounterView: View {
    @State var count = 0
    init() { print("init") }

    var body: some View {
        Button("Tap: \(count)") { count += 1 }
    }
}
</code></pre>
<p><code inline="">init()</code> does <strong>NOT</strong> run when count changes.<br>
Only the <code inline="">body</code> recomputes.</p>
<hr>
<h1>3. Using .onAppear and .onDisappear</h1>
<p>These replace UIKit’s <code inline="">viewWillAppear</code> and <code inline="">viewDidDisappear</code>.</p>
<h3>When <code inline="">.onAppear</code> triggers</h3>
<ul>
<li>
<p>First time the view comes onscreen</p>
</li>
<li>
<p>After navigating back to a screen</p>
</li>
<li>
<p>After sheet/destination appears</p>
</li>
</ul>
<h3>When <code inline="">.onDisappear</code> triggers</h3>
<ul>
<li>
<p>When view leaves the screen</p>
</li>
<li>
<p>When replaced by another view</p>
</li>
</ul>
<p>Example:</p>
<pre><code class="language-swift">.onAppear { print("Shown") }
.onDisappear { print("Hidden") }
</code></pre>
<hr>
<h1>4. SwiftUI State Management Overview</h1>
<h2>4.1 <code inline="">@State</code></h2>
<ul>
<li>
<p>For local, simple data</p>
</li>
<li>
<p>Stored inside view’s backing storage</p>
</li>
</ul>
<h2>4.2 <code inline="">@Binding</code></h2>
<ul>
<li>
<p>Allows child view to mutate parent <code inline="">@State</code></p>
</li>
</ul>
<h2>4.3 <code inline="">@ObservedObject</code></h2>
<ul>
<li>
<p>For reference-type external data models</p>
</li>
<li>
<p>Responds to <code inline="">objectWillChange</code></p>
</li>
</ul>
<h2>4.4 <code inline="">@StateObject</code></h2>
<ul>
<li>
<p>Create and own an observable object <strong>once</strong> in the view lifecycle</p>
</li>
<li>
<p>Use when the view owns the object</p>
</li>
</ul>
<h2>4.5 <code inline="">@EnvironmentObject</code></h2>
<ul>
<li>
<p>For shared app-wide data</p>
</li>
<li>
<p>Must be injected from parent</p>
</li>
</ul>
<h2>4.6 <code inline="">@Environment</code></h2>
<ul>
<li>
<p>System values (colorScheme, scenePhase, locale ...)</p>
</li>
</ul>
<p>Examples:</p>
<pre><code class="language-swift">@Environment(\.scenePhase) var scenePhase
</code></pre>
<hr>
<h1>5. Scene Life Cycle (App-Level Lifecycle)</h1>
<p>SwiftUI apps rely on the <strong>Scene API</strong>.</p>
<h3>Structure:</h3>
<pre><code class="language-swift">@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
</code></pre>
<h2>5.1 Scene Types</h2>
<h3><strong>WindowGroup</strong></h3>
<ul>
<li>
<p>Default scene</p>
</li>
<li>
<p>Supports multi-window on iPad &amp; macOS</p>
</li>
<li>
<p>Spawns new instances for each window</p>
</li>
</ul>
<h3><strong>DocumentGroup</strong></h3>
<ul>
<li>
<p>For document-based apps (Pages, Notes)</p>
</li>
</ul>
<h3><strong>MenuBarExtra (macOS)</strong></h3>
<ul>
<li>
<p>Menu bar apps</p>
</li>
</ul>
<hr>
<h1>6. Scene Phases</h1>
<p>SwiftUI exposes lifecycle via <code inline="">scenePhase</code>.</p>
<pre><code class="language-swift">@Environment(\.scenePhase) var scenePhase
</code></pre>
<h3>Phases</h3>
<ul>
<li>
<p><code inline="">.active</code> – app is in foreground</p>
</li>
<li>
<p><code inline="">.inactive</code> – transitioning (e.g., phone call overlay)</p>
</li>
<li>
<p><code inline="">.background</code> – app not visible</p>
</li>
</ul>
<h3>Listening to changes</h3>
<pre><code class="language-swift">.onChange(of: scenePhase) { phase in
    switch phase {
    case .active: print("App Active")
    case .inactive: print("App Inactive")
    case .background: print("App Background")
    }
}
</code></pre>
<p>This is the SwiftUI equivalent of:</p>
<ul>
<li>
<p><code inline="">applicationDidBecomeActive</code></p>
</li>
<li>
<p><code inline="">applicationDidEnterBackground</code></p>
</li>
</ul>
<hr>
<h1>7. Single Scene vs Multi-Scene Apps</h1>
<h2>7.1 Single Scene (default)</h2>
<p>Use when:</p>
<ul>
<li>
<p>App does not need multiple windows</p>
</li>
<li>
<p>Common for iPhone apps</p>
</li>
<li>
<p>Simpler state management</p>
</li>
</ul>
<p>Example:</p>
<pre><code class="language-swift">WindowGroup {
    ContentView()
}.handlesExternalEvents(matching: [])
</code></pre>
<h2>7.2 Multi-Scene</h2>
<p>Use when:</p>
<ul>
<li>
<p>iPad apps supporting multiple windows</p>
</li>
<li>
<p>macOS apps needing multiple document views</p>
</li>
<li>
<p>Apps like Notes, Safari, Files</p>
</li>
</ul>
<p>Example:</p>
<pre><code class="language-swift">@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup("Main Window") {
            ContentView()
        }

        WindowGroup("Secondary Window") {
            SettingsView()
        }
    }
}
</code></pre>
<hr>
<h1>8. App Life Cycle in SwiftUI vs UIKit</h1>

Concept | SwiftUI | UIKit
-- | -- | --
App launch | ScenePhase (active) | application didFinishLaunching
App goes to background | scenePhase .background | applicationDidEnterBackground
View appears | .onAppear | viewWillAppear
View disappears | .onDisappear | viewDidDisappear


<hr>
<h1>9. Handling App Launch Logic</h1>
<p>Use <code inline="">@main</code> App initializer or <code inline="">.task</code> modifier.</p>
<pre><code class="language-swift">@main
struct MyApp: App {
    init() {
        // initial setup
    }

    var body: some Scene {
        WindowGroup { ContentView() }
    }
}
</code></pre>
<p>Or inside a view:</p>
<pre><code class="language-swift">.task {
    await viewModel.loadData()
}
</code></pre>
<hr>
<h1>10. View Identity &amp; .id()</h1>
<p>Changing an <code inline="">.id()</code> forces SwiftUI to recreate a view.</p>
<p>Example:</p>
<pre><code class="language-swift">List(items) { item in
    Row(item: item)
}
.id(UUID()) // forces reload
</code></pre>
<hr>
<h1>11. Listening to State Changes</h1>
<h2>11.1 <code inline="">.onChange(of:)</code></h2>
<pre><code class="language-swift">.onChange(of: viewModel.value) { newValue in
    print(newValue)
}
</code></pre>
<h2>11.2 Combine publishers</h2>
<pre><code class="language-swift">.onReceive(timer) { _ in
    // update UI
}
</code></pre>
<h2>11.3 Swift Concurrency</h2>
<pre><code class="language-swift">.task(id: someState) {
    await viewModel.load()
}
</code></pre>
<hr>
<h1>12. Common SwiftUI Lifecycle Mistakes</h1>
<ul>
<li>
<p>Using <code inline="">@ObservedObject</code> instead of <code inline="">@StateObject</code></p>
</li>
<li>
<p>Modifying state inside <code inline="">body</code></p>
</li>
<li>
<p>Performing async work in <code inline="">onAppear</code> without <code inline="">Task</code></p>
</li>
<li>
<p>Forgetting to handle scenePhase transitions</p>
</li>
<li>
<p>Expecting view <code inline="">init()</code> to behave like UIKit lifecycle</p>
</li>
</ul>
<hr>
<h1>13. Summary</h1>
<p>SwiftUI is declarative and state-driven:</p>
<ul>
<li>
<p>Views are recreated often</p>
</li>
<li>
<p>Body recomputes when state changes</p>
</li>
<li>
<p>Scene lifecycle replaces traditional app delegate</p>
</li>
<li>
<p>Multi-scene is useful for iPad/macOS apps</p>
</li>
<li>
<p><code inline="">scenePhase</code>, tasks, and state wrappers drive the app’s behavior</p>
</li>
</ul>
<p>Let me know if you want diagrams, code samples, animations, or UIKit-to-SwiftUI comparison tables!</p></body></html>

# ✅ some vs any in SwiftUI
Swift has two ways to use protocols as types:
- Opaque types → some
- Existential types → any

  - They behave differently and are used in different scenarios.

## 🔵 some – Opaque Type
Meaning:
“I will return one specific concrete type, but I am hiding which one.”

- Key Properties
  - Compiler knows the exact type at compile time.
  - Caller does not know the concrete type.
  - Fast (no dynamic dispatch / no heap boxing).
  - Used a lot in SwiftUI, especially for View-building.

Example
```
var body: some View {
    Text("Hello")
}
```
- Here, body always returns one specific View type, even if it’s complex after modifiers.

- When to use some
  - When you want static dispatch (better performance).
  - When returning a single, fixed type, but want to hide it.
  - Almost always for SwiftUI views.

## 🔴 any – Existential Type
Meaning:
“I can store any type that conforms to this protocol.”

- Key Properties
  - Used for heterogeneous collections and values of multiple types.
  - Dynamic dispatch (slower, uses runtime lookup).
  - Does not require the same underlying concrete type.
  - Can erase type differences.

Example
```
let items: [any View] = [
    Text("A"),
    Image(systemName: "star")
]
```
You cannot write this using some View because the elements have different types.

- When to use any
  - When you need to store multiple different concrete types that conform to a protocol.
  - In architectures/abstractions like:
    - Repositories
    - Logging
    - Network managers

# ⚡ SwiftUI Practical Differences
- 1. body must use some View

Why?
- Because SwiftUI builds a type tree of views at compile time.
- Returning any View would erase too much type information.

❌ Not allowed:
```
var body: any View { ... }
```
- 2. Dynamic view switching requires any View or conditional some View
Using any View:
```
var content: any View {
    if isLoggedIn {
        return Text("Home")
    } else {
        return Text("Login")
    }
}
```

Using some View with type consistency:
```
var body: some View {
    Group {
        if isLoggedIn {
            HomeView()
        } else {
            LoginView()
        }
    }
}
```
Group allows both branches to produce the same overall concrete type.

## 🧠 Summary Table

<img width="748" height="365" alt="Screenshot 2025-11-19 at 1 48 22 AM" src="https://github.com/user-attachments/assets/abbdbf5e-4ce2-4a97-b5a0-b7bf96778ff8" />

# ✅ What is ViewBuilder in SwiftUI?
ViewBuilder is a special SwiftUI attribute (a result builder) that allows you to write multiple views inside a closure and SwiftUI will combine them into a single view.

In short:

ViewBuilder lets you write “declarative UI code” with multiple views inside one closure — without needing return statements.
- 🔵 Why Does SwiftUI Need ViewBuilder?

In normal Swift functions, you must return one value.

But in SwiftUI, you often write:
```
var body: some View {
    VStack {
        Text("Hello")
        Image(systemName: "star")
    }
}
```

The closure inside VStack { ... } actually contains two different views.

Without @ViewBuilder, this would be illegal Swift code — you can’t return two values.

- SwiftUI solves this using ViewBuilder, which:
  - Accepts multiple children
  - Infers layout containers (TupleView)
  - Automatically builds a combined view

## 🔶 What ViewBuilder Actually Does

This:
```
VStack {
    Text("Hello")
    Image("star")
}

```
Is transformed into code like:
```
ViewBuilder.buildBlock(
    Text("Hello"),
    Image("star")
)
```

And then SwiftUI internally wraps them in a TupleView.

This is thanks to result builder functions:

- buildBlock

- buildOptional

- buildEither

- buildArray

## 📦 Where is @ViewBuilder used?

You see it almost everywhere in SwiftUI:

- 1. In containers
```
VStack { ... }
HStack { ... }
ZStack { ... }
Form { ... }
List { ... }
```
- 2. In body (implicitly)

You don’t need to write it — SwiftUI adds it automatically.

- 3. In custom view initializers

You can write your own ViewBuilder-powered APIs:
```
struct CustomCard<Content: View>: View {
    @ViewBuilder var content: () -> Content

    var body: some View {
        VStack {
            content()
        }
    }
}
```
## 🔥 Conditional Views with ViewBuilder

ViewBuilder supports if and switch:
```
VStack {
    Text("Title")

    if isLoggedIn {
        Text("Welcome back")
    } else {
        Text("Please sign in")
    }
}
```

This works because ViewBuilder rewrites it using:
- buildEither(first:)
- buildEither(second:)
- buildOptional

## 🧠 Summary (Interview-Level)
<img width="818" height="326" alt="Screenshot 2025-11-19 at 1 52 09 AM" src="https://github.com/user-attachments/assets/4a4d0c28-dc8b-4f1e-a482-25e05ea3aa3c" />
