<html><head></head><body><h1>SwiftUI — Common Differences</h1><p>A collection of commonly asked SwiftUI comparison questions for iOS interviews.</p><hr><h1>1. <code inline="">@State</code> vs <code inline="">@Binding</code></h1><p>This is one of the most important SwiftUI questions.</p><h2><code inline="">@State</code></h2><p><code inline="">@State</code> is used when a view <strong>owns and manages its own local state</strong>.</p><pre><code class="language-swift">struct CounterView: View {
    @State private var count = 0

    var body: some View {
        VStack {
            Text("\(count)")

            Button("Increment") {
                count += 1
            }
        }
    }
}
</code></pre><p>Here:</p><pre><code class="language-text">CounterView
    ↓
owns count
    ↓
@State
</code></pre><p>When <code inline="">count</code> changes, SwiftUI reevaluates the view.</p><hr><h2><code inline="">@Binding</code></h2><p><code inline="">@Binding</code> is used when a view <strong>doesn't own the state</strong>, but needs read/write access to state owned by another view.</p><pre><code class="language-swift">struct ParentView: View {
    @State private var isOn = false

    var body: some View {
        ToggleView(isOn: $isOn)
    }
}

struct ToggleView: View {
    @Binding var isOn: Bool

    var body: some View {
        Toggle("Enabled", isOn: $isOn)
    }
}
</code></pre><p>Relationship:</p><pre><code class="language-text">ParentView
    │
    │ owns
    ↓
@State isOn
    │
    │ $isOn
    ↓
@Binding
    │
    ↓
Child View
</code></pre><h3>Memory Trick</h3><pre><code class="language-text">@State
→ I OWN the state.

@Binding
→ I BORROW the state.
</code></pre><hr><h1>2. <code inline="">@State</code> vs <code inline="">@StateObject</code></h1><h2><code inline="">@State</code></h2><p>Best for simple <strong>value-type UI state</strong>:</p><pre><code class="language-swift">@State private var isLoading = false
@State private var selectedTab = 0
@State private var name = ""
</code></pre><hr><h2><code inline="">@StateObject</code></h2><p>Used when the view <strong>owns the lifecycle of an ObservableObject</strong>.</p><pre><code class="language-swift">final class UserViewModel: ObservableObject {
    @Published var name = ""
}

struct UserView: View {
    @StateObject private var viewModel = UserViewModel()

    var body: some View {
        Text(viewModel.name)
    }
}
</code></pre><p>SwiftUI maintains the object's identity across view redraws.</p><h3>Memory Trick</h3><pre><code class="language-text">@State
→ Value-type state

@StateObject
→ Reference-type ObservableObject owned by the view
</code></pre><hr><h1>3. <code inline="">@StateObject</code> vs <code inline="">@ObservedObject</code></h1><p>Both work with <code inline="">ObservableObject</code>.</p><p>The important difference is <strong>ownership</strong>.</p><h2><code inline="">@StateObject</code></h2><p>The view <strong>creates/owns</strong> the object.</p><pre><code class="language-swift">struct HomeView: View {
    @StateObject private var viewModel = HomeViewModel()

    var body: some View {
        Text(viewModel.title)
    }
}
</code></pre><hr><h2><code inline="">@ObservedObject</code></h2><p>The object is <strong>provided by someone else</strong>.</p><pre><code class="language-swift">struct HomeView: View {
    @ObservedObject var viewModel: HomeViewModel

    var body: some View {
        Text(viewModel.title)
    }
}
</code></pre><p>For example:</p><pre><code class="language-swift">struct ParentView: View {
    @StateObject private var viewModel = HomeViewModel()

    var body: some View {
        HomeView(viewModel: viewModel)
    }
}
</code></pre><h3>Memory Trick</h3><pre><code class="language-text">@StateObject
→ I CREATE / OWN it.

@ObservedObject
→ Someone else CREATED / OWNS it.
</code></pre><hr><h1>4. <code inline="">@ObservedObject</code> vs <code inline="">@EnvironmentObject</code></h1><h2><code inline="">@ObservedObject</code></h2><p>Dependency is passed explicitly.</p><pre><code class="language-swift">ChildView(viewModel: viewModel)
</code></pre><p>Then:</p><pre><code class="language-swift">@ObservedObject var viewModel: ViewModel
</code></pre><p>Relationship:</p><pre><code class="language-text">Parent
   ↓ explicitly passes
Child
</code></pre><hr><h2><code inline="">@EnvironmentObject</code></h2><p>The object is injected into the SwiftUI environment.</p><pre><code class="language-swift">@main
struct MyApp: App {
    @StateObject private var appState = AppState()

    var body: some Scene {
        WindowGroup {
            ContentView()
                .environmentObject(appState)
        }
    }
}
</code></pre><p>Any descendant can access it:</p><pre><code class="language-swift">struct ProfileView: View {
    @EnvironmentObject var appState: AppState

    var body: some View {
        Text(appState.username)
    }
}
</code></pre><h3>Memory Trick</h3><pre><code class="language-text">@ObservedObject
→ Explicit dependency

@EnvironmentObject
→ Shared environment dependency
</code></pre><hr><h1>5. <code inline="">@Environment</code> vs <code inline="">@EnvironmentObject</code></h1><h2><code inline="">@Environment</code></h2><p>Used to read values provided by SwiftUI or custom environment values.</p><p>Examples include:</p><pre><code class="language-swift">@Environment(\.colorScheme) private var colorScheme
@Environment(\.dismiss) private var dismiss
</code></pre><hr><h2><code inline="">@EnvironmentObject</code></h2><p>Used to access an <code inline="">ObservableObject</code> injected into the environment.</p><pre><code class="language-swift">@EnvironmentObject var session: SessionManager
</code></pre><h3>Difference</h3><pre><code class="language-text">@Environment
→ Environment values / dependencies

@EnvironmentObject
→ ObservableObject from environment
</code></pre><hr><h1>6. <code inline="">@Published</code> vs <code inline="">@State</code></h1><p>These are often confused.</p><h2><code inline="">@State</code></h2><p>SwiftUI property wrapper for view-owned state:</p><pre><code class="language-swift">@State private var isLoading = false
</code></pre><hr><h2><code inline="">@Published</code></h2><p>Used inside an <code inline="">ObservableObject</code> to publish changes:</p><pre><code class="language-swift">final class ViewModel: ObservableObject {
    @Published var isLoading = false
}
</code></pre><p>Relationship:</p><pre><code class="language-text">@Published
    ↓
ObservableObject
    ↓
SwiftUI observes changes
</code></pre><h3>Memory Trick</h3><pre><code class="language-text">@State
→ State in View

@Published
→ State inside ObservableObject
</code></pre><hr><h1>7. <code inline="">@State</code> vs <code inline="">@Binding</code> vs <code inline="">@ObservedObject</code></h1><p>A useful mental model:</p><pre><code class="language-text">@State
    ↓
Own simple state

@Binding
    ↓
Access parent's state

@StateObject
    ↓
Own ObservableObject

@ObservedObject
    ↓
Observe externally-owned ObservableObject
</code></pre><hr><h1>8. <code inline="">VStack</code> vs <code inline="">HStack</code> vs <code inline="">ZStack</code></h1><h2><code inline="">VStack</code></h2><p>Arranges views vertically.</p><pre><code class="language-swift">VStack {
    Text("Title")
    Text("Subtitle")
    Button("Continue") {}
}
</code></pre><p>Result:</p><pre><code class="language-text">Title
Subtitle
Button
</code></pre><hr><h2><code inline="">HStack</code></h2><p>Arranges views horizontally.</p><pre><code class="language-swift">HStack {
    Image(systemName: "person")
    Text("Marwa")
}
</code></pre><p>Result:</p><pre><code class="language-text">[Image] [Marwa]
</code></pre><hr><h2><code inline="">ZStack</code></h2><p>Places views on top of each other.</p><pre><code class="language-swift">ZStack {
    Color.blue
    Text("Hello")
}
</code></pre><p>Conceptually:</p><pre><code class="language-text">┌──────────────┐
│              │
│    Hello     │
│              │
└──────────────┘
</code></pre><h3>Memory Trick</h3><pre><code class="language-text">VStack → Vertical
HStack → Horizontal
ZStack → Overlap
</code></pre><hr><h1>9. <code inline="">Spacer</code> vs <code inline="">padding</code></h1><h2><code inline="">Spacer</code></h2><p>Consumes available space inside a stack.</p><pre><code class="language-swift">HStack {
    Text("Left")

    Spacer()

    Text("Right")
}
</code></pre><p>Result:</p><pre><code class="language-text">Left                         Right
</code></pre><hr><h2><code inline="">padding</code></h2><p>Adds space <strong>around a view</strong>.</p><pre><code class="language-swift">Text("Hello")
    .padding()
</code></pre><p>Conceptually:</p><pre><code class="language-text">┌────────────────────┐
│      padding       │
│    ┌──────────┐    │
│    │  Hello   │    │
│    └──────────┘    │
└────────────────────┘
</code></pre><h3>Memory Trick</h3><pre><code class="language-text">Spacer
→ Takes available space

padding
→ Adds space around a view
</code></pre><hr><h1>10. <code inline="">frame</code> vs <code inline="">fixedSize</code></h1><h2><code inline="">frame</code></h2><p>Controls the proposed/allowed size of a view.</p><pre><code class="language-swift">Text("Hello")
    .frame(width: 200, height: 100)
</code></pre><hr><h2><code inline="">fixedSize</code></h2><p>Prevents a view from being compressed or truncated by fitting it to its ideal size.</p><pre><code class="language-swift">Text("A very long text")
    .fixedSize()
</code></pre><h3>Difference</h3><pre><code class="language-text">frame
→ Define available/proposed size

fixedSize
→ Preserve ideal content size
</code></pre><hr><h1>11. <code inline="">.frame(maxWidth: .infinity)</code> vs <code inline="">Spacer()</code></h1><p>These are frequently used for layout.</p><h3><code inline="">.frame(maxWidth: .infinity)</code></h3><p>Makes the view take all available horizontal space:</p><pre><code class="language-swift">Text("Hello")
    .frame(maxWidth: .infinity)
</code></pre><hr><h3><code inline="">Spacer()</code></h3><p>Pushes neighboring views apart:</p><pre><code class="language-swift">HStack {
    Text("Left")
    Spacer()
    Text("Right")
}
</code></pre><h3>Difference</h3><pre><code class="language-text">frame(maxWidth: .infinity)
→ View expands

Spacer
→ Empty flexible space pushes views
</code></pre><hr><h1>12. <code inline="">padding</code> vs <code inline="">offset</code></h1><h2><code inline="">padding</code></h2><p>Changes the layout around a view.</p><pre><code class="language-swift">Text("Hello")
    .padding(.top, 20)
</code></pre><p>It affects layout.</p><hr><h2><code inline="">offset</code></h2><p>Visually moves a view without changing the space it occupies in the layout.</p><pre><code class="language-swift">Text("Hello")
    .offset(y: 20)
</code></pre><p>Conceptually:</p><pre><code class="language-text">padding
→ Changes layout

offset
→ Changes visual position
</code></pre><p>This distinction is important for overlays and animations.</p><hr><h1>13. <code inline="">.background</code> vs <code inline="">.overlay</code></h1><h2><code inline="">background</code></h2><p>Places content <strong>behind</strong> the view.</p><pre><code class="language-swift">Text("Hello")
    .background(Color.yellow)
</code></pre><p>Conceptually:</p><pre><code class="language-text">Background
   ↓
┌──────────────┐
│    Hello     │
└──────────────┘
</code></pre><hr><h2><code inline="">overlay</code></h2><p>Places content <strong>on top</strong> of the view.</p><pre><code class="language-swift">Text("Hello")
    .overlay {
        Circle()
    }
</code></pre><p>Conceptually:</p><pre><code class="language-text">Text
  ↓
Overlay
  ↓
On top
</code></pre><h3>Memory Trick</h3><pre><code class="language-text">background
→ Behind

overlay
→ On top
</code></pre><hr><h1>14. <code inline="">ZStack</code> vs <code inline="">.overlay</code></h1><p>Both can visually layer views.</p><h2><code inline="">ZStack</code></h2><p>Used to compose multiple sibling views:</p><pre><code class="language-swift">ZStack {
    Image("background")
    Text("Hello")
}
</code></pre><hr><h2><code inline="">.overlay</code></h2><p>Attaches another view to an existing view:</p><pre><code class="language-swift">Image("background")
    .overlay {
        Text("Hello")
    }
</code></pre><h3>Difference</h3><pre><code class="language-text">ZStack
→ General layered container

overlay
→ Layer content on a specific view
</code></pre><hr><h1>15. <code inline="">List</code> vs <code inline="">LazyVStack</code></h1><h2><code inline="">List</code></h2><p>SwiftUI's higher-level list component.</p><pre><code class="language-swift">List(items) { item in
    Text(item.name)
}
</code></pre><p>Provides built-in behavior such as:</p><ul><li><p>Scrolling</p></li><li><p>Cell-like presentation</p></li><li><p>Platform-specific styling</p></li><li><p>List interactions</p></li></ul><hr><h2><code inline="">LazyVStack</code></h2><p>A vertical stack that creates children lazily as needed.</p><pre><code class="language-swift">ScrollView {
    LazyVStack {
        ForEach(items) { item in
            Text(item.name)
        }
    }
}
</code></pre><h3>Difference</h3><pre><code class="language-text">List
→ Full-featured list component

LazyVStack
→ Lazy vertical layout inside a container
</code></pre><hr><h1>16. <code inline="">VStack</code> vs <code inline="">LazyVStack</code></h1><h2><code inline="">VStack</code></h2><p>Creates all its children as part of its layout.</p><pre><code class="language-swift">VStack {
    ForEach(items) { item in
        Text(item.name)
    }
}
</code></pre><hr><h2><code inline="">LazyVStack</code></h2><p>Creates views lazily as they become needed.</p><pre><code class="language-swift">ScrollView {
    LazyVStack {
        ForEach(items) { item in
            Text(item.name)
        }
    }
}
</code></pre><h3>When to use</h3><pre><code class="language-text">Small number of views
→ VStack

Large / scrollable collection
→ LazyVStack
</code></pre><hr><h1>17. <code inline="">LazyVStack</code> vs <code inline="">LazyHStack</code></h1><pre><code class="language-text">LazyVStack
→ Vertical lazy layout

LazyHStack
→ Horizontal lazy layout
</code></pre><p>Example:</p><pre><code class="language-swift">ScrollView(.horizontal) {
    LazyHStack {
        ForEach(items) {
            ItemView(item: $0)
        }
    }
}
</code></pre><p>Common use case:</p><pre><code class="language-text">Horizontal carousel
→ ScrollView(.horizontal)
→ LazyHStack
</code></pre><hr><h1>18. <code inline="">ScrollView</code> vs <code inline="">List</code></h1><h2><code inline="">ScrollView</code></h2><p>Provides scrolling but doesn't provide list behavior by itself.</p><pre><code class="language-swift">ScrollView {
    VStack {
        ...
    }
}
</code></pre><p>You control the layout.</p><hr><h2><code inline="">List</code></h2><p>Provides a structured list with platform behavior.</p><pre><code class="language-swift">List {
    Text("Item 1")
    Text("Item 2")
}
</code></pre><h3>Difference</h3><pre><code class="language-text">ScrollView
→ Scrolling container

List
→ Scrolling + list semantics/behavior
</code></pre><hr><h1>19. <code inline="">ForEach</code> vs <code inline="">List</code></h1><p>These are not alternatives.</p><p><code inline="">ForEach</code> generates views from a collection.</p><pre><code class="language-swift">ForEach(items) { item in
    Text(item.name)
}
</code></pre><p><code inline="">List</code> provides the container:</p><pre><code class="language-swift">List {
    ForEach(items) { item in
        Text(item.name)
    }
}
</code></pre><p>Think:</p><pre><code class="language-text">List
→ Container

ForEach
→ Generates repeated views
</code></pre><hr><h1>20. <code inline="">NavigationStack</code> vs <code inline="">NavigationView</code></h1><p><code inline="">NavigationView</code> is the older navigation API.</p><p>Modern SwiftUI uses:</p><pre><code class="language-swift">NavigationStack {
    ...
}
</code></pre><p><code inline="">NavigationStack</code> supports a more explicit navigation model and path-based navigation.</p><p>Example:</p><pre><code class="language-swift">NavigationStack {
    NavigationLink("Details") {
        DetailsView()
    }
}
</code></pre><p>For programmatic navigation:</p><pre><code class="language-swift">@State private var path = NavigationPath()

NavigationStack(path: $path) {
    ...
}
</code></pre><h3>Memory Trick</h3><pre><code class="language-text">NavigationView
→ Older API

NavigationStack
→ Modern navigation API
</code></pre><hr><h1>21. <code inline="">NavigationStack</code> vs <code inline="">NavigationPath</code></h1><h2><code inline="">NavigationStack</code></h2><p>Provides the navigation container.</p><pre><code class="language-swift">NavigationStack {
    ...
}
</code></pre><hr><h2><code inline="">NavigationPath</code></h2><p>Represents the navigation state/path.</p><pre><code class="language-swift">@State private var path = NavigationPath()

NavigationStack(path: $path) {
    ...
}
</code></pre><p>You can modify it:</p><pre><code class="language-swift">path.append(Product(id: 1))
</code></pre><p>or:</p><pre><code class="language-swift">path.removeLast()
</code></pre><h3>Difference</h3><pre><code class="language-text">NavigationStack
→ Navigation container

NavigationPath
→ Navigation state
</code></pre><hr><h1>22. <code inline="">sheet</code> vs <code inline="">fullScreenCover</code></h1><h2><code inline="">sheet</code></h2><p>Presents content modally, generally with a sheet presentation style.</p><pre><code class="language-swift">.sheet(isPresented: $showDetails) {
    DetailsView()
}
</code></pre><hr><h2><code inline="">fullScreenCover</code></h2><p>Presents content covering the entire screen.</p><pre><code class="language-swift">.fullScreenCover(isPresented: $showDetails) {
    DetailsView()
}
</code></pre><h3>Difference</h3><pre><code class="language-text">sheet
→ Sheet presentation

fullScreenCover
→ Full-screen modal presentation
</code></pre><hr><h1>23. <code inline="">.sheet(isPresented:)</code> vs <code inline="">.sheet(item:)</code></h1><h2><code inline="">isPresented</code></h2><p>Uses a Boolean:</p><pre><code class="language-swift">@State private var showDetails = false

.sheet(isPresented: $showDetails) {
    DetailsView()
}
</code></pre><p>Good when you only need:</p><pre><code class="language-text">Show / Don't show
</code></pre><hr><h2><code inline="">item</code></h2><p>Uses an optional identifiable item:</p><pre><code class="language-swift">@State private var selectedUser: User?
</code></pre><p>Then:</p><pre><code class="language-swift">.sheet(item: $selectedUser) { user in
    UserDetailsView(user: user)
}
</code></pre><p>Good when the presented screen depends on <strong>which item was selected</strong>.</p><h3>Memory Trick</h3><pre><code class="language-text">isPresented
→ Boolean

item
→ Optional Identifiable object
</code></pre><hr><h1>24. <code inline="">@ViewBuilder</code> vs <code inline="">View</code></h1><h2><code inline="">View</code></h2><p>Represents a SwiftUI view.</p><pre><code class="language-swift">struct ContentView: View {
    var body: some View {
        Text("Hello")
    }
}
</code></pre><hr><h2><code inline="">@ViewBuilder</code></h2><p>Allows a closure to contain multiple view expressions that SwiftUI combines into a view hierarchy.</p><pre><code class="language-swift">@ViewBuilder
var content: some View {
    Text("Hello")
    Image(systemName: "star")
}
</code></pre><p>Without <code inline="">@ViewBuilder</code>, multiple view expressions generally cannot simply be returned as a single value.</p><h3>Memory Trick</h3><pre><code class="language-text">View
→ A view

@ViewBuilder
→ Builds multiple view expressions into one view hierarchy
</code></pre><hr><h1>25. <code inline="">some View</code> vs <code inline="">any View</code></h1><p>This is an important Swift/SwiftUI interview question.</p><h2><code inline="">some View</code></h2><p>An opaque return type.</p><pre><code class="language-swift">var body: some View {
    Text("Hello")
}
</code></pre><p>The concrete type is hidden from the caller, but the compiler knows it.</p><p>Think:</p><pre><code class="language-text">some View
→ One specific concrete type
→ Hidden from caller
</code></pre><hr><h2><code inline="">any View</code></h2><p>An existential.</p><pre><code class="language-swift">let view: any View
</code></pre><p>It can represent different types conforming to <code inline="">View</code>.</p><p>Think:</p><pre><code class="language-text">any View
→ Any type conforming to View
</code></pre><h3>Important</h3><p><code inline="">some View</code> is generally preferred for SwiftUI view composition and <code inline="">body</code>.</p><hr><h1>26. <code inline="">AnyView</code> vs <code inline="">some View</code></h1><h2><code inline="">AnyView</code></h2><p>Type-erases a SwiftUI view.</p><pre><code class="language-swift">let view = AnyView(
    Text("Hello")
)
</code></pre><p>Useful when you genuinely need type erasure.</p><hr><h2><code inline="">some View</code></h2><p>Keeps the concrete type known to the compiler while hiding it from the API consumer.</p><pre><code class="language-swift">var body: some View {
    Text("Hello")
}
</code></pre><h3>Difference</h3><pre><code class="language-text">some View
→ Opaque type
→ Concrete type still known by compiler

AnyView
→ Type erasure
→ Concrete type erased
</code></pre><p>Avoid unnecessary <code inline="">AnyView</code> because it can remove useful compile-time type information and may complicate SwiftUI's view optimization.</p><hr><h1>27. <code inline="">onAppear</code> vs <code inline="">task</code></h1><h2><code inline="">onAppear</code></h2><p>Runs when the view appears.</p><pre><code class="language-swift">.onAppear {
    loadData()
}
</code></pre><hr><h2><code inline="">task</code></h2><p>Runs an asynchronous task associated with the view.</p><pre><code class="language-swift">.task {
    await loadData()
}
</code></pre><p>It is especially convenient for Swift concurrency.</p><pre><code class="language-swift">.task {
    let result = await api.fetchUsers()
}
</code></pre><h3>Difference</h3><pre><code class="language-text">onAppear
→ Synchronous lifecycle callback

task
→ Async task associated with the view
</code></pre><p>The task can also be cancelled when the associated view disappears.</p><hr><h1>28. <code inline="">.task</code> vs <code inline="">.task(id:)</code></h1><h2><code inline="">.task</code></h2><p>Runs when the view appears.</p><pre><code class="language-swift">.task {
    await loadData()
}
</code></pre><hr><h2><code inline="">.task(id:)</code></h2><p>Runs when the view appears and when the specified ID changes.</p><pre><code class="language-swift">.task(id: searchText) {
    await search(searchText)
}
</code></pre><p>Conceptually:</p><pre><code class="language-text">.task
→ Run for this view lifecycle

.task(id:)
→ Re-run when ID changes
</code></pre><hr><h1>29. <code inline="">onChange</code> vs <code inline="">.task(id:)</code></h1><p>Both can react to changing values.</p><h2><code inline="">onChange</code></h2><p>Explicitly reacts to a value changing:</p><pre><code class="language-swift">.onChange(of: searchText) {
    search(searchText)
}
</code></pre><hr><h2><code inline="">.task(id:)</code></h2><p>Creates/restarts an asynchronous task when the ID changes:</p><pre><code class="language-swift">.task(id: searchText) {
    await search(searchText)
}
</code></pre><h3>Difference</h3><pre><code class="language-text">onChange
→ React to change

task(id:)
→ Manage an async task tied to a changing identity
</code></pre><hr><h1>30. <code inline="">ObservableObject</code> vs <code inline="">@Observable</code></h1><p>Modern SwiftUI can use the Observation framework.</p><p>Older/common approach:</p><pre><code class="language-swift">final class ViewModel: ObservableObject {
    @Published var name = ""
}
</code></pre><p>Observation approach:</p><pre><code class="language-swift">@Observable
final class ViewModel {
    var name = ""
}
</code></pre><h3>Concept</h3><pre><code class="language-text">ObservableObject
→ Combine-based observation model

@Observable
→ Swift Observation framework
</code></pre><p>The newer Observation approach can provide more fine-grained observation than <code inline="">ObservableObject</code>.</p><hr><h1>31. <code inline="">@Published</code> vs Observation</h1><p>With <code inline="">ObservableObject</code>:</p><pre><code class="language-swift">final class ViewModel: ObservableObject {
    @Published var name = ""
}
</code></pre><p>With Observation:</p><pre><code class="language-swift">@Observable
final class ViewModel {
    var name = ""
}
</code></pre><p>The major difference is that <code inline="">@Published</code> explicitly marks properties for Combine-based publishing, while the Observation framework tracks property access and changes through its observation system.</p><hr><h1>32. <code inline="">@StateObject</code> vs <code inline="">@State</code> with <code inline="">@Observable</code></h1><p>With the Observation framework, an <code inline="">@Observable</code> reference type can be stored using <code inline="">@State</code>:</p><pre><code class="language-swift">@State private var viewModel = ViewModel()
</code></pre><p>where:</p><pre><code class="language-swift">@Observable
final class ViewModel {
    var name = ""
}
</code></pre><p>This differs from the older:</p><pre><code class="language-swift">@StateObject
private var viewModel = ViewModel()
</code></pre><p>used with:</p><pre><code class="language-swift">ObservableObject
</code></pre><h3>Modern mental model</h3><pre><code class="language-text">ObservableObject
→ @StateObject / @ObservedObject

@Observable
→ @State / environment-based Observation APIs
</code></pre><hr><h1>33. <code inline="">@Binding</code> vs <code inline="">inout</code></h1><p>These can look similar because both allow mutation.</p><h2><code inline="">@Binding</code></h2><p>Connects SwiftUI state between views.</p><pre><code class="language-swift">struct ChildView: View {
    @Binding var isOn: Bool
}
</code></pre><hr><h2><code inline="">inout</code></h2><p>Allows a function to modify a variable passed by reference-like access for the duration of the call.</p><pre><code class="language-swift">func update(_ value: inout Int) {
    value += 1
}
</code></pre><h3>Difference</h3><pre><code class="language-text">@Binding
→ Persistent connection to SwiftUI state

inout
→ Temporary mutable access during a function call
</code></pre><hr><h1>34. <code inline="">@MainActor</code> vs <code inline="">DispatchQueue.main</code></h1><p>Both relate to main-thread UI work, but they belong to different concurrency models.</p><h2><code inline="">DispatchQueue.main</code></h2><p>GCD:</p><pre><code class="language-swift">DispatchQueue.main.async {
    updateUI()
}
</code></pre><hr><h2><code inline="">@MainActor</code></h2><p>Swift Concurrency:</p><pre><code class="language-swift">@MainActor
final class ViewModel {
    var state = ""
}
</code></pre><p>or:</p><pre><code class="language-swift">await MainActor.run {
    updateUI()
}
</code></pre><h3>Memory Trick</h3><pre><code class="language-text">DispatchQueue.main
→ GCD

@MainActor
→ Swift Concurrency
</code></pre><p>For modern Swift concurrency code, <code inline="">@MainActor</code> is generally the preferred model for actor-isolated UI state.</p><hr><h1>35. <code inline="">View</code> struct vs <code inline="">UIView</code></h1><p>This is an important conceptual difference.</p><h2>SwiftUI <code inline="">View</code></h2><p>Usually a lightweight <strong>value type</strong> describing UI.</p><pre><code class="language-swift">struct ProfileView: View {
    var body: some View {
        Text("Profile")
    }
}
</code></pre><p>SwiftUI can recreate these view values frequently.</p><hr><h2>UIKit <code inline="">UIView</code></h2><p>A reference-type object representing an actual view instance.</p><pre><code class="language-swift">let view = UIView()
</code></pre><h3>Difference</h3><pre><code class="language-text">SwiftUI View
→ Value-type description of UI

UIKit UIView
→ Reference-type UI object
</code></pre><p>This is one of the fundamental differences between SwiftUI and UIKit.</p><hr><h1>36. SwiftUI State-Driven vs UIKit Imperative UI</h1><h2>UIKit</h2><p>You typically tell the UI <strong>what to do</strong>:</p><pre><code class="language-swift">label.text = "Loading..."
button.isEnabled = false
spinner.startAnimating()
</code></pre><p>Imperative:</p><pre><code class="language-text">Event
 ↓
Modify UI
</code></pre><hr><h2>SwiftUI</h2><p>You update state:</p><pre><code class="language-swift">isLoading = true
</code></pre><p>and the UI describes what it should look like for that state:</p><pre><code class="language-swift">if isLoading {
    ProgressView()
} else {
    ContentView()
}
</code></pre><p>Declarative:</p><pre><code class="language-text">State
 ↓
UI description
 ↓
SwiftUI updates rendered UI
</code></pre><h3>Memory Trick</h3><pre><code class="language-text">UIKit
→ "Do this."

SwiftUI
→ "This is what the UI should look like."
</code></pre><hr><h1>37. <code inline="">@State</code> vs <code inline="">let</code></h1><p>A normal <code inline="">let</code> property does not trigger SwiftUI updates when changed because it cannot change.</p><pre><code class="language-swift">let name: String
</code></pre><p><code inline="">@State</code> represents mutable state owned by the view:</p><pre><code class="language-swift">@State private var name = ""
</code></pre><p>When it changes:</p><pre><code class="language-swift">name = "Marwa"
</code></pre><p>SwiftUI can reevaluate the view.</p><hr><h1>38. <code inline="">id</code> vs <code inline="">tag</code></h1><h2><code inline="">.id()</code></h2><p>Changes a view's identity.</p><pre><code class="language-swift">Text("Hello")
    .id("hello")
</code></pre><p>Changing the ID can cause SwiftUI to treat the view as a different view.</p><hr><h2><code inline="">.tag()</code></h2><p>Associates a value with a view, commonly used with selection-based controls.</p><p>Example:</p><pre><code class="language-swift">Picker("Tab", selection: $selection) {
    Text("Home")
        .tag(0)

    Text("Profile")
        .tag(1)
}
</code></pre><h3>Difference</h3><pre><code class="language-text">id
→ View identity

tag
→ Selection/value associated with a view
</code></pre><hr><h1>39. <code inline="">equatable()</code> vs <code inline="">id()</code></h1><h2><code inline="">.equatable()</code></h2><p>Allows SwiftUI to use equality to determine whether an <code inline="">Equatable</code> view's content needs updating.</p><pre><code class="language-swift">MyView(model: model)
    .equatable()
</code></pre><hr><h2><code inline="">.id()</code></h2><p>Changes the identity of the view.</p><pre><code class="language-swift">MyView()
    .id(userID)
</code></pre><h3>Difference</h3><pre><code class="language-text">equatable
→ Compare content

id
→ Identify view instance
</code></pre><hr><h1>40. <code inline="">GeometryReader</code> vs <code inline="">PreferenceKey</code></h1><h2><code inline="">GeometryReader</code></h2><p>Allows a view to read geometry information.</p><pre><code class="language-swift">GeometryReader { proxy in
    Text("Width: \(proxy.size.width)")
}
</code></pre><p>Useful for:</p><ul><li><p>Size</p></li><li><p>Position</p></li><li><p>Coordinate spaces</p></li></ul><hr><h2><code inline="">PreferenceKey</code></h2><p>Allows child views to communicate information <strong>up the view hierarchy</strong>.</p><p>Conceptually:</p><pre><code class="language-text">Child
  ↓
PreferenceKey
  ↓
Parent
</code></pre><p>Useful for custom layout measurements and communicating child information to ancestors.</p><h3>Memory Trick</h3><pre><code class="language-text">GeometryReader
→ Read geometry

PreferenceKey
→ Send information upward
</code></pre><hr><h1>Quick Interview Cheat Sheet</h1>
Question | Short Answer
-- | --
@State vs @Binding | Own state vs access parent's state
@State vs @StateObject | Value state vs owned ObservableObject
@StateObject vs @ObservedObject | Own object vs observe external object
@ObservedObject vs @EnvironmentObject | Explicit dependency vs environment dependency
@Environment vs @EnvironmentObject | Environment values vs ObservableObject
@Published vs @State | ObservableObject publishing vs view state
VStack vs HStack | Vertical vs horizontal
ZStack vs overlay | Layered container vs overlay on a view
Spacer vs padding | Flexible space vs surrounding space
padding vs offset | Layout space vs visual movement
frame vs fixedSize | Proposed/allowed size vs ideal content size
List vs LazyVStack | Full list component vs lazy layout
VStack vs LazyVStack | Normal vs lazy creation
ScrollView vs List | Scrolling container vs list component
ForEach vs List | Generates views vs container
NavigationStack vs NavigationPath | Navigation container vs navigation state
sheet vs fullScreenCover | Sheet vs full-screen modal
sheet(isPresented:) vs sheet(item:) | Boolean vs identifiable item
some View vs any View | Opaque type vs existential
some View vs AnyView | Opaque type vs type erasure
onAppear vs task | Lifecycle callback vs async task
task vs task(id:) | Lifecycle task vs task tied to ID
onChange vs task(id:) | React to change vs async task lifecycle
ObservableObject vs @Observable | Combine observation vs Observation framework
@Published vs Observation | Explicit publishing vs property tracking
@Binding vs inout | SwiftUI state connection vs temporary function mutation
@MainActor vs DispatchQueue.main | Swift Concurrency vs GCD
SwiftUI View vs UIKit UIView | Value description vs reference object
id vs tag | View identity vs selection value
equatable vs id | Compare content vs identify view
GeometryReader vs PreferenceKey | Read geometry vs communicate upward

<hr><h1>Most Important Ones to Memorize</h1><p>For a Senior iOS interview, prioritize these:</p><pre><code class="language-text">1.  @State vs @Binding
2.  @State vs @StateObject
3.  @StateObject vs @ObservedObject
4.  @ObservedObject vs @EnvironmentObject
5.  @Published vs @State
6.  @Observable vs ObservableObject
7.  VStack vs HStack vs ZStack
8.  List vs LazyVStack
9.  VStack vs LazyVStack
10. ScrollView vs List
11. NavigationStack vs NavigationPath
12. sheet vs fullScreenCover
13. sheet(isPresented:) vs sheet(item:)
14. some View vs any View
15. some View vs AnyView
16. onAppear vs task
17. task vs task(id:)
18. onChange vs task(id:)
19. padding vs offset
20. frame vs fixedSize
21. Spacer vs padding
22. background vs overlay
23. @MainActor vs DispatchQueue.main
24. SwiftUI View vs UIKit UIView
25. SwiftUI declarative vs UIKit imperative
</code></pre><h1>Final Memory Map</h1><pre><code class="language-text">                         SwiftUI
                            │
          ┌─────────────────┼─────────────────┐
          │                 │                 │
        State             Layout           Lifecycle
          │                 │                 │
       @State            VStack            onAppear
       @Binding           HStack            task
       @StateObject       ZStack            task(id:)
       @ObservedObject    Spacer            onChange
       @Environment       padding
       @Observable        frame
       @Published         LazyVStack
          │                 │
          └──────────┬──────┘
                     │
                 Navigation
                     │
              NavigationStack
              NavigationPath
              sheet
              fullScreenCover
</code></pre><h1>Final Interview Formula</h1><p>For every SwiftUI comparison, answer in this order:</p><pre><code class="language-text">1. What is it?
       ↓
2. What's the key difference?
       ↓
3. Who owns the state?
       ↓
4. When would I use it?
       ↓
5. Give a small code example.
</code></pre><p>The most important SwiftUI concept behind many of these questions is:</p><pre><code class="language-text">STATE
  ↓
SwiftUI observes state
  ↓
View body is reevaluated
  ↓
UI reflects the new state
</code></pre><p>This is the fundamental shift from UIKit's <strong>imperative UI</strong> to SwiftUI's <strong>declarative, state-driven UI</strong>.</p></body></html>