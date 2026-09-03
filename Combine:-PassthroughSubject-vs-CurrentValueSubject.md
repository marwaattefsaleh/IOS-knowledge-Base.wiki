<html><head></head><body><h1>Combine: <code inline="">PassthroughSubject</code> vs <code inline="">CurrentValueSubject</code></h1><h2>Overview</h2><p>Both <code inline="">PassthroughSubject</code> and <code inline="">CurrentValueSubject</code> are Combine <strong>Subjects</strong>.</p><p>A Subject is both:</p><ol><li><p>A <strong>Publisher</strong> — other objects can subscribe to it.</p></li><li><p>A <strong>Subscriber</strong> — you can send values into it using <code inline="">send()</code>.</p></li></ol><p>The main difference is:</p><pre><code class="language-text">PassthroughSubject
→ Sends values only to current subscribers.
→ Does NOT store the latest value.

CurrentValueSubject
→ Stores the latest value.
→ New subscribers immediately receive the current value.
</code></pre><h3>Easy Memory Trick</h3><pre><code class="language-text">PassthroughSubject  → Event
CurrentValueSubject → State
</code></pre><hr><h1>1. <code inline="">PassthroughSubject</code></h1><h2>What is <code inline="">PassthroughSubject</code>?</h2><p><code inline="">PassthroughSubject</code> is a Subject that <strong>does not store any value</strong>.</p><p>When you call:</p><pre><code class="language-swift">subject.send(value)
</code></pre><p>the value is immediately passed to the subscribers that are currently subscribed.</p><p>If there are <strong>no subscribers</strong>, the value is lost.</p><hr><h2>Basic Example</h2><pre><code class="language-swift">import Combine

let subject = PassthroughSubject&lt;String, Never&gt;()

let cancellable = subject
    .sink { value in
        print("Received: \(value)")
    }

subject.send("Hello")
subject.send("World")
</code></pre><h3>Input</h3><pre><code class="language-text">subject.send("Hello")
subject.send("World")
</code></pre><h3>Output</h3><pre><code class="language-text">Received: Hello
Received: World
</code></pre><p>The subscriber was already connected when the values were sent.</p><hr><h1>What happens if we subscribe later?</h1><pre><code class="language-swift">import Combine

let subject = PassthroughSubject&lt;String, Never&gt;()

subject.send("Hello")

let cancellable = subject
    .sink { value in
        print("Received: \(value)")
    }

subject.send("World")
</code></pre><h3>Input</h3><pre><code class="language-text">send("Hello")
↓
subscribe
↓
send("World")
</code></pre><h3>Output</h3><pre><code class="language-text">Received: World
</code></pre><p>The subscriber <strong>does not receive <code inline="">"Hello"</code></strong>.</p><p>Why?</p><p>Because <code inline="">PassthroughSubject</code> doesn't store the value.</p><pre><code class="language-text">PassthroughSubject

send("Hello")
      ↓
No subscriber
      ↓
❌ Value is lost

subscribe
      ↓

send("World")
      ↓
Subscriber
      ↓
"World"
</code></pre><hr><h1>Multiple Subscribers</h1><p>Each subscriber receives values emitted while it is subscribed.</p><pre><code class="language-swift">import Combine

let subject = PassthroughSubject&lt;Int, Never&gt;()

let first = subject
    .sink {
        print("Subscriber 1:", $0)
    }

subject.send(1)

let second = subject
    .sink {
        print("Subscriber 2:", $0)
    }

subject.send(2)
</code></pre><h3>Output</h3><pre><code class="language-text">Subscriber 1: 1

Subscriber 1: 2
Subscriber 2: 2
</code></pre><p>Notice that Subscriber 2 did not receive <code inline="">1</code>.</p><p>It subscribed <strong>after</strong> <code inline="">1</code> was emitted.</p><hr><h1>2. <code inline="">CurrentValueSubject</code></h1><h2>What is <code inline="">CurrentValueSubject</code>?</h2><p><code inline="">CurrentValueSubject</code> is a Subject that <strong>stores its current/latest value</strong>.</p><p>It requires an initial value:</p><pre><code class="language-swift">CurrentValueSubject&lt;Value, Failure&gt;(initialValue)
</code></pre><p>When a new subscriber subscribes, it immediately receives the current value.</p><hr><h2>Basic Example</h2><pre><code class="language-swift">import Combine

let subject = CurrentValueSubject&lt;String, Never&gt;("Initial")

let cancellable = subject
    .sink { value in
        print("Received:", value)
    }

subject.send("Hello")
subject.send("World")
</code></pre><h3>Input</h3><pre><code class="language-text">Initial
send("Hello")
send("World")
</code></pre><h3>Output</h3><pre><code class="language-text">Received: Initial
Received: Hello
Received: World
</code></pre><p>The important difference is that the subscriber immediately receives the <strong>current value</strong>.</p><hr><h1>New Subscriber Receives the Latest Value</h1><pre><code class="language-swift">import Combine

let subject = CurrentValueSubject&lt;String, Never&gt;("Initial")

subject.send("Hello")

let cancellable = subject
    .sink { value in
        print("Received:", value)
    }
</code></pre><h3>Output</h3><pre><code class="language-text">Received: Hello
</code></pre><p>Why?</p><p>Because <code inline="">CurrentValueSubject</code> stored:</p><pre><code class="language-text">Current value = "Hello"
</code></pre><p>When the subscriber joined:</p><pre><code class="language-text">subscribe
    ↓
CurrentValueSubject
    ↓
"Hello"
</code></pre><hr><h1>Current Value</h1><p>One additional feature of <code inline="">CurrentValueSubject</code> is that you can access its current value using:</p><pre><code class="language-swift">subject.value
</code></pre><p>Example:</p><pre><code class="language-swift">import Combine

let subject = CurrentValueSubject&lt;Int, Never&gt;(0)

print(subject.value)

subject.send(10)

print(subject.value)

subject.send(20)

print(subject.value)
</code></pre><h3>Output</h3><pre><code class="language-text">0
10
20
</code></pre><p>So:</p><pre><code class="language-text">subject.value
</code></pre><p>always represents the <strong>latest value</strong>.</p><hr><h1>Comparing the Two</h1><h2>Same Scenario</h2><p>Suppose we send a value before subscribing.</p><h3><code inline="">PassthroughSubject</code></h3><pre><code class="language-swift">let subject = PassthroughSubject&lt;Int, Never&gt;()

subject.send(10)

let cancellable = subject
    .sink {
        print($0)
    }
</code></pre><h3>Output</h3><pre><code class="language-text">Nothing
</code></pre><p>The value was lost because there was no subscriber.</p><hr><h3><code inline="">CurrentValueSubject</code></h3><pre><code class="language-swift">let subject = CurrentValueSubject&lt;Int, Never&gt;(0)

subject.send(10)

let cancellable = subject
    .sink {
        print($0)
    }
</code></pre><h3>Output</h3><pre><code class="language-text">10
</code></pre><p>Because <code inline="">CurrentValueSubject</code> remembers its current value.</p><hr><h1>Real-World Examples</h1><h2>Use <code inline="">PassthroughSubject</code> for Events</h2><p><code inline="">PassthroughSubject</code> is usually appropriate for <strong>events that happen at a point in time</strong>.</p><p>Examples:</p><pre><code class="language-text">Button tapped
Navigation requested
Show alert
Logout requested
Refresh triggered
Notification received
</code></pre><p>For example:</p><pre><code class="language-swift">let refreshSubject = PassthroughSubject&lt;Void, Never&gt;()

refreshSubject
    .sink {
        print("Refresh triggered")
    }

refreshSubject.send(())
</code></pre><p>There is no meaningful "current refresh".</p><p>A refresh is an <strong>event</strong>.</p><hr><h1>Use <code inline="">CurrentValueSubject</code> for State</h1><p><code inline="">CurrentValueSubject</code> is useful when you have a <strong>state that has a current value</strong>.</p><p>Examples:</p><pre><code class="language-text">Username
Password
Loading state
Selected tab
Current user
Network status
Shopping cart
</code></pre><p>Example:</p><pre><code class="language-swift">let username = CurrentValueSubject&lt;String, Never&gt;("")

username.send("Marwa")
</code></pre><p>Now:</p><pre><code class="language-swift">print(username.value)
</code></pre><p>produces:</p><pre><code class="language-text">Marwa
</code></pre><p>A new subscriber also immediately receives:</p><pre><code class="language-text">Marwa
</code></pre><hr><h1>Example: Login Form</h1><p>A very common example is a login form.</p><pre><code class="language-swift">let username = CurrentValueSubject&lt;String, Never&gt;("")
let password = CurrentValueSubject&lt;String, Never&gt;("")
</code></pre><p>The initial state is:</p><pre><code class="language-text">username = ""
password = ""
</code></pre><p>Then:</p><pre><code class="language-swift">username.send("marwa@example.com")
password.send("123456")
</code></pre><p>The current state becomes:</p><pre><code class="language-text">username = "marwa@example.com"
password = "123456"
</code></pre><p>You can then combine the latest values:</p><pre><code class="language-swift">username
    .combineLatest(password)
    .map { username, password in
        !username.isEmpty &amp;&amp; !password.isEmpty
    }
    .sink { isValid in
        print("Login valid:", isValid)
    }
</code></pre><p>This is a good example of combining:</p><pre><code class="language-text">CurrentValueSubject
        +
combineLatest
        ↓
Current form state
</code></pre><hr><h1><code inline="">PassthroughSubject</code> as an Event Bus</h1><p>For example, suppose you want to notify the UI that an error occurred:</p><pre><code class="language-swift">let errorSubject = PassthroughSubject&lt;Error, Never&gt;()
</code></pre><p>When an error happens:</p><pre><code class="language-swift">errorSubject.send(error)
</code></pre><p>The subscriber receives the event.</p><p>There is usually no reason for a new subscriber to receive an <strong>old error event</strong>.</p><p>Therefore:</p><pre><code class="language-text">Error happened
→ Event
→ PassthroughSubject
</code></pre><p>is appropriate.</p><hr><h1><code inline="">CurrentValueSubject</code> as State</h1><p>Suppose you track whether the app is loading:</p><pre><code class="language-swift">let isLoading = CurrentValueSubject&lt;Bool, Never&gt;(false)
</code></pre><p>Initially:</p><pre><code class="language-text">false
</code></pre><p>Start loading:</p><pre><code class="language-swift">isLoading.send(true)
</code></pre><p>Finish loading:</p><pre><code class="language-swift">isLoading.send(false)
</code></pre><p>A new subscriber should know the current loading state immediately.</p><p>Therefore:</p><pre><code class="language-text">Loading state
→ State
→ CurrentValueSubject
</code></pre><p>is appropriate.</p><hr><h1>Important Difference: Initial Value</h1><h2><code inline="">PassthroughSubject</code></h2><p>Doesn't require an initial value:</p><pre><code class="language-swift">let subject = PassthroughSubject&lt;Int, Never&gt;()
</code></pre><p>There is no current value.</p><hr><h2><code inline="">CurrentValueSubject</code></h2><p>Requires an initial value:</p><pre><code class="language-swift">let subject = CurrentValueSubject&lt;Int, Never&gt;(0)
</code></pre><p>The initial value is immediately available to subscribers.</p><hr><h1>Comparison Table</h1>
Feature | PassthroughSubject | CurrentValueSubject
-- | -- | --
Stores latest value? | ❌ No | ✅ Yes
Requires initial value? | ❌ No | ✅ Yes
New subscriber gets previous value? | ❌ No | ✅ Current value
Has .value property? | ❌ No | ✅ Yes
Best for | Events | State
Example | Button tap | Loading state
Value can be lost? | ✅ Yes | ❌ Current value is retained
Sends to current subscribers? | ✅ | ✅

<hr><h1>Timeline Comparison</h1><h2><code inline="">PassthroughSubject</code></h2><pre><code class="language-text">Time →

send(1)
   ↓
No subscriber
   ↓
❌ Lost

subscribe
   ↓

send(2)
   ↓
Subscriber receives 2
</code></pre><hr><h2><code inline="">CurrentValueSubject</code></h2><pre><code class="language-text">Time →

initial value = 0

send(1)
   ↓
current value = 1

subscribe
   ↓
Subscriber immediately receives 1

send(2)
   ↓
Subscriber receives 2
</code></pre><hr><h1>Interview Answer</h1><p>If the interviewer asks:</p><blockquote><p><strong>"What's the difference between PassthroughSubject and CurrentValueSubject?"</strong></p></blockquote><p>A strong answer is:</p><blockquote><p>"<code inline="">PassthroughSubject</code> is used mainly for events. It doesn't store a value, so it only delivers values to subscribers that are currently subscribed. If a value is sent when there are no subscribers, that value is lost.</p><p><code inline="">CurrentValueSubject</code> is used mainly for state. It stores the latest value and requires an initial value. When a new subscriber subscribes, it immediately receives the current value. It also exposes the current value through its <code inline="">.value</code> property."</p></blockquote><hr><h1>Easy Memory Trick</h1><pre><code class="language-text">PassthroughSubject
        ↓
     EVENT
        ↓
"Something happened"

CurrentValueSubject
        ↓
      STATE
        ↓
"What is the current value?"
</code></pre><h3>Examples</h3><pre><code class="language-text">Button tapped        → PassthroughSubject
Navigation event     → PassthroughSubject
Refresh requested    → PassthroughSubject
Error occurred       → PassthroughSubject

Loading state        → CurrentValueSubject
Selected tab         → CurrentValueSubject
Username             → CurrentValueSubject
Network status       → CurrentValueSubject
</code></pre><hr><h1>Interview Follow-Up: Subject vs Publisher</h1><p>A common follow-up question is:</p><blockquote><p><strong>"Why would I use a Subject instead of just a Publisher?"</strong></p></blockquote><p>A Publisher normally describes a <strong>stream of values that consumers subscribe to</strong>.</p><p>A Subject gives you a way to <strong>inject/send values into that stream</strong>:</p><pre><code class="language-swift">subject.send(value)
</code></pre><p>So you can think of:</p><pre><code class="language-text">Publisher
   ↓
Read/Subscribe

Subject
   ↓
Read/Subscribe + Send values
</code></pre><p>For example:</p><pre><code class="language-swift">let subject = PassthroughSubject&lt;Int, Never&gt;()

let publisher = subject.eraseToAnyPublisher()
</code></pre><p>Consumers can subscribe to <code inline="">publisher</code>, while your code keeps the ability to call:</p><pre><code class="language-swift">subject.send(10)
</code></pre><p>This is commonly useful for exposing a read-only publisher while keeping control over who can send values.</p></body></html>