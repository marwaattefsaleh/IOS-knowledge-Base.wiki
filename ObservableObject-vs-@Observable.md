<html><head></head><body><h1>ObservableObject vs @Observable</h1><p>Both <code inline="">ObservableObject</code> and <code inline="">@Observable</code> are used to make model/view-model changes observable by SwiftUI.</p><h2>1. ObservableObject</h2><p><code inline="">ObservableObject</code> is the older, <strong>Combine-based</strong> observation system.</p><pre><code class="language-swift">import Combine

class UserViewModel: ObservableObject {
    @Published var name = ""
    @Published var age = 0
}
</code></pre><p>In SwiftUI:</p><pre><code class="language-swift">struct UserView: View {
    @StateObject private var viewModel = UserViewModel()

    var body: some View {
        Text(viewModel.name)
    }
}
</code></pre><h3>Key points</h3><ul><li><p>Comes from <code inline="">Combine</code>.</p></li><li><p>Usually requires <code inline="">@Published</code> for observable properties.</p></li><li><p>Commonly used with:</p><ul><li><p><code inline="">@StateObject</code></p></li><li><p><code inline="">@ObservedObject</code></p></li><li><p><code inline="">@EnvironmentObject</code></p></li></ul></li><li><p>Works with older iOS versions.</p></li><li><p>Changes are propagated through <code inline="">objectWillChange</code>.</p></li></ul><hr><h2>2. @Observable</h2><p><code inline="">@Observable</code> is the newer observation system introduced with <strong>Swift 5.9 / iOS 17</strong>.</p><pre><code class="language-swift">import Observation

@Observable
class UserViewModel {
    var name = ""
    var age = 0
}
</code></pre><p>In SwiftUI:</p><pre><code class="language-swift">struct UserView: View {
    @State private var viewModel = UserViewModel()

    var body: some View {
        Text(viewModel.name)
    }
}
</code></pre><h3>Key points</h3><ul><li><p>Comes from the <code inline="">Observation</code> framework.</p></li><li><p>No <code inline="">@Published</code> is required.</p></li><li><p>Provides <strong>property-level observation</strong>.</p></li><li><p>SwiftUI tracks which properties a view actually reads.</p></li><li><p>Can result in more granular view updates.</p></li><li><p>Designed to work naturally with SwiftUI's newer observation system.</p></li></ul><hr><h2>3. Comparison</h2>
Feature | ObservableObject | @Observable
-- | -- | --
Framework | Combine | Observation
Introduced | Older SwiftUI approach | Swift 5.9 / iOS 17
Declaration | class VM: ObservableObject | @Observable class VM
@Published | Usually required | Not required
Observation | objectWillChange | Automatic property tracking
SwiftUI ownership | @StateObject / @ObservedObject | @State
Granularity | Object-level notifications | Property-level tracking
iOS 16 support | Yes | No
Recommended for new iOS 17+ code | Legacy approach | Preferred

<hr><h2>4. Why @Observable can be more efficient</h2><p>Consider:</p><pre><code class="language-swift">@Observable
class UserViewModel {
    var name = ""
    var age = 0
}
</code></pre><p>And:</p><pre><code class="language-swift">struct UserView: View {
    @State private var viewModel = UserViewModel()

    var body: some View {
        Text(viewModel.name)
    }
}
</code></pre><p>The view reads only <code inline="">name</code>.</p><p>If <code inline="">age</code> changes:</p><pre><code class="language-swift">viewModel.age += 1
</code></pre><p>SwiftUI can determine that this view does not depend on <code inline="">age</code>, so it does not need to update because of that change.</p><p>This is one of the important advantages of the new Observation system.</p><hr><h2>5. Migration Example</h2><h3>Before — ObservableObject</h3><pre><code class="language-swift">class LoginViewModel: ObservableObject {
    @Published var username = ""
    @Published var isLoading = false
}
</code></pre><pre><code class="language-swift">struct LoginView: View {
    @StateObject private var viewModel = LoginViewModel()

    var body: some View {
        TextField("Username", text: $viewModel.username)
    }
}
</code></pre><h3>After — @Observable</h3><pre><code class="language-swift">@Observable
class LoginViewModel {
    var username = ""
    var isLoading = false
}
</code></pre><pre><code class="language-swift">struct LoginView: View {
    @State private var viewModel = LoginViewModel()

    var body: some View {
        TextField("Username", text: $viewModel.username)
    }
}
</code></pre><p>Notice that:</p><ul><li><p><code inline="">ObservableObject</code> → removed</p></li><li><p><code inline="">@Published</code> → removed</p></li><li><p><code inline="">@StateObject</code> → <code inline="">@State</code></p></li><li><p><code inline="">Combine</code> → <code inline="">Observation</code></p></li></ul><hr><h2>6. Important Interview Point</h2><blockquote><p><strong><code inline="">ObservableObject</code> uses Combine's publisher-based observation model, while <code inline="">@Observable</code> uses Swift's newer Observation framework with automatic property-level tracking. <code inline="">@Observable</code> eliminates the need for <code inline="">@Published</code> and can provide more granular updates.</strong></p></blockquote><h3>When to use which?</h3><p><strong>Use <code inline="">@Observable</code> when:</strong></p><ul><li><p>Your minimum iOS version is <strong>17+</strong>.</p></li><li><p>You're writing new SwiftUI code.</p></li><li><p>You want the modern Observation system.</p></li></ul><p><strong>Use <code inline="">ObservableObject</code> when:</strong></p><ul><li><p>You need to support <strong>iOS 16 or earlier</strong>.</p></li><li><p>You're working with an existing Combine-based architecture.</p></li><li><p>You specifically need Combine publishers such as <code inline="">$property</code>.</p></li></ul></body></html>