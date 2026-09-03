<html><head></head><body><h1>Combine: <code inline="">debounce</code> vs <code inline="">throttle</code></h1><h2>Overview</h2><p><code inline="">debounce</code> and <code inline="">throttle</code> are Combine operators used to <strong>control how frequently values are emitted</strong>.</p><p>They are especially useful when dealing with:</p><ul><li><p>Search fields</p></li><li><p>User typing</p></li><li><p>Button taps</p></li><li><p>Scroll events</p></li><li><p>Network requests</p></li><li><p>Rapid UI events</p></li></ul><p>The easiest way to remember them:</p><pre><code class="language-text">debounce  → Wait until things STOP
throttle  → Limit how often things can happen
</code></pre><hr><h1>1. <code inline="">debounce</code></h1><h2>What is <code inline="">debounce</code>?</h2><p><code inline="">debounce</code> waits for a specified amount of time after receiving a value.</p><p>If another value arrives before the time expires, the timer is <strong>reset</strong>.</p><p>The value is emitted only when there has been <strong>no new value for the entire interval</strong>.</p><h3>Mental Model</h3><pre><code class="language-text">Values:
A --- B --- C -------- D

debounce interval = 300ms

A → ❌
B → ❌
C → ❌
        300ms of silence
              ↓
              C → ✅

D → 300ms of silence → D → ✅
</code></pre><p>In other words:</p><blockquote><p><strong>"Give me the latest value after the input has stopped changing for a certain amount of time."</strong></p></blockquote><hr><h1>Code Example</h1><pre><code class="language-swift">import Combine

let subject = PassthroughSubject&lt;String, Never&gt;()

let cancellable = subject
    .debounce(for: .milliseconds(300), scheduler: RunLoop.main)
    .sink { value in
        print("Received:", value)
    }

subject.send("S")
subject.send("Sw")
subject.send("Swi")
subject.send("Swif")
subject.send("Swift")
</code></pre><p>If all values arrive within less than 300ms of each other, the output will effectively be:</p><pre><code class="language-text">Received: Swift
</code></pre><h3>Input</h3><pre><code class="language-text">S
Sw
Swi
Swif
Swift
</code></pre><h3>Output</h3><pre><code class="language-text">Swift
</code></pre><p>Because each new value resets the 300ms timer.</p><hr><h1>Real-World Example: Search</h1><p>Imagine a user types:</p><pre><code class="language-text">S
Sw
Swi
Swif
Swift
</code></pre><p>Without debounce:</p><pre><code class="language-text">S     → API request
Sw    → API request
Swi   → API request
Swif  → API request
Swift → API request
</code></pre><p>That's <strong>5 network requests</strong>.</p><p>With debounce:</p><pre><code class="language-text">S
 ↓
Sw
 ↓
Swi
 ↓
Swif
 ↓
Swift
 ↓
300ms without typing
 ↓
API request
</code></pre><p>Only one request is made:</p><pre><code class="language-text">Swift → API request
</code></pre><h3>Typical Combine code</h3><pre><code class="language-swift">searchText
    .debounce(
        for: .milliseconds(300),
        scheduler: RunLoop.main
    )
    .removeDuplicates()
    .sink { query in
        search(query)
    }
</code></pre><p>This is one of the most common uses of <code inline="">debounce</code>.</p><hr><h1>2. <code inline="">throttle</code></h1><h2>What is <code inline="">throttle</code>?</h2><p><code inline="">throttle</code> limits how frequently values can be emitted.</p><p>Instead of waiting for the input to stop, it creates a <strong>time window</strong> and allows values to be emitted at most once during that window.</p><h3>Mental Model</h3><pre><code class="language-text">Values:
A B C D E F G H

throttle interval = 1 second

A B C D E F
↓
A → ✅

G H
↓
G → ✅
</code></pre><p>The exact value emitted within each window depends on the <code inline="">latest</code> parameter.</p><p>The important concept is:</p><blockquote><p><strong>"Don't let values through more than once per time interval."</strong></p></blockquote><hr><h1>Code Example</h1><pre><code class="language-swift">import Combine

let subject = PassthroughSubject&lt;Int, Never&gt;()

let cancellable = subject
    .throttle(
        for: .seconds(1),
        scheduler: RunLoop.main,
        latest: true
    )
    .sink { value in
        print("Received:", value)
    }

subject.send(1)
subject.send(2)
subject.send(3)
subject.send(4)
</code></pre><p>If all four values arrive within the same 1-second window, you won't get all four immediately.</p><p>With:</p><pre><code class="language-swift">latest: true
</code></pre><p>the latest value in the window can be emitted:</p><pre><code class="language-text">Received: 4
</code></pre><hr><h1><code inline="">latest</code> Parameter</h1><p><code inline="">throttle</code> has an important parameter:</p><pre><code class="language-swift">latest: Bool
</code></pre><p>It determines whether the latest value received during the interval should be emitted.</p><h2><code inline="">latest: true</code></h2><p>The latest value in the interval is emitted.</p><pre><code class="language-text">Input:

1 2 3 4
|-------|  1 second

Output:

1
      4
</code></pre><p>The exact timing depends on when the publisher starts emitting and the scheduler.</p><hr><h2><code inline="">latest: false</code></h2><p>The latest value is not emitted at the end of the interval.</p><p>Instead, the first value allowed by the throttle window is used.</p><p>Conceptually:</p><pre><code class="language-text">Input:

1 2 3 4 5 6

Output:

1       5
</code></pre><p>So remember:</p><pre><code class="language-text">latest: true
→ Keep the latest value

latest: false
→ Don't emit the latest buffered value
</code></pre><hr><h1><code inline="">debounce</code> vs <code inline="">throttle</code></h1><p>Consider a user continuously generating events:</p><pre><code class="language-text">Time →

A   B   C   D   E   F   G
|---|---|---|---|---|---|
</code></pre><h2><code inline="">debounce</code></h2><p>It waits for silence.</p><pre><code class="language-text">A B C D E F G
            ↓
       stop
            ↓
            G
</code></pre><p>Output:</p><pre><code class="language-text">G
</code></pre><hr><h2><code inline="">throttle</code></h2><p>It limits the frequency.</p><pre><code class="language-text">A B C D E F G
↓       ↓       ↓
A       D       G
</code></pre><p>The exact output depends on the interval and <code inline="">latest</code> setting.</p><hr><h1>Main Difference</h1>
  | debounce | throttle
-- | -- | --
Main idea | Wait for silence | Limit frequency
Emits while events continue? | ❌ Usually no | ✅ Yes
Resets timer when a new value arrives? | ✅ Yes | ❌ No
Best for | Search/input | Continuous events
Typical example | Search API | Scroll events
Goal | Get value after user stops | Don't process too frequently

<hr><h1>Timeline Example</h1><p>Assume:</p><pre><code class="language-text">interval = 1 second
</code></pre><p>Input:</p><pre><code class="language-text">0s    0.2s   0.4s   0.6s       2s
 A      B      C      D         E
</code></pre><h2><code inline="">debounce</code></h2><p>The timer keeps resetting:</p><pre><code class="language-text">A → reset
B → reset
C → reset
D → reset

1 second after D
        ↓
        D
</code></pre><p>Then:</p><pre><code class="language-text">E
↓
1 second of silence
↓
E
</code></pre><p>Output approximately:</p><pre><code class="language-text">D
E
</code></pre><hr><h2><code inline="">throttle</code></h2><p>The publisher is limited to one emission per time window.</p><p>Conceptually:</p><pre><code class="language-text">0s ───────── 1s ───────── 2s

A B C D       E
↓             ↓
A             E
</code></pre><p>Instead of waiting for the input to stop, throttle allows processing periodically.</p><hr><h1>Real-World Use Cases</h1><h2>Use <code inline="">debounce</code> for Search</h2><pre><code class="language-text">User typing
     ↓
debounce
     ↓
API request
</code></pre><p>Example:</p><pre><code class="language-swift">searchText
    .debounce(
        for: .milliseconds(300),
        scheduler: RunLoop.main
    )
</code></pre><p>Why?</p><p>You don't want an API request for every keystroke.</p><hr><h2>Use <code inline="">throttle</code> for Scroll Events</h2><p>Suppose a user scrolls continuously:</p><pre><code class="language-text">scroll
scroll
scroll
scroll
scroll
scroll
scroll
</code></pre><p>You might want to process the scroll position at most every 100ms:</p><pre><code class="language-swift">scrollPosition
    .throttle(
        for: .milliseconds(100),
        scheduler: RunLoop.main,
        latest: true
    )
</code></pre><p>This prevents expensive processing from happening for every single scroll event.</p><hr><h1>Another Example: Button Taps</h1><p>Suppose a user rapidly taps a button:</p><pre><code class="language-text">Tap Tap Tap Tap Tap
</code></pre><h3><code inline="">debounce</code></h3><p>Only process after the user stops tapping:</p><pre><code class="language-text">Tap Tap Tap Tap Tap
                 ↓
              silence
                 ↓
               Action
</code></pre><h3><code inline="">throttle</code></h3><p>Allow an action at most once within a given interval:</p><pre><code class="language-text">Tap Tap Tap Tap Tap
↓         ↓
Action    Action
</code></pre><p>So the choice depends on the desired behavior.</p><hr><h1>Interview Answer</h1><p>If the interviewer asks:</p><blockquote><p><strong>"What's the difference between debounce and throttle in Combine?"</strong></p></blockquote><p>A strong answer is:</p><blockquote><p>"<code inline="">debounce</code> waits for a period of inactivity. Every new value resets the timer, so the publisher emits only after no new value has arrived during the specified interval. It's commonly used for search fields to avoid making a network request for every keystroke.</p><p><code inline="">throttle</code> limits how frequently values are emitted. It allows values through at a controlled rate instead of waiting for the input to stop. It's useful for high-frequency events such as scrolling, gestures, or repeated button taps."</p></blockquote><hr><h1>Easy Memory Trick</h1><pre><code class="language-text">debounce
    ↓
"Wait until STOP"
    ↓
Search text

throttle
    ↓
"Slow it DOWN"
    ↓
Scroll / frequent events
</code></pre><p>Or:</p><pre><code class="language-text">DEBOUNCE
→ "Stop typing, then tell me."

THROTTLE
→ "Tell me, but not too often."
</code></pre><hr><h1>Common Interview Follow-Up</h1><h3>Why is <code inline="">debounce</code> better for search?</h3><p>Because search input changes rapidly:</p><pre><code class="language-text">S
Sw
Swi
Swif
Swift
</code></pre><p>We usually care about the <strong>final query after the user pauses</strong>, not every intermediate query.</p><p>Therefore:</p><pre><code class="language-swift">searchText
    .debounce(for: .milliseconds(300), scheduler: RunLoop.main)
</code></pre><p>is appropriate.</p><hr><h3>Why is <code inline="">throttle</code> better for scrolling?</h3><p>Scrolling can produce a very large number of events:</p><pre><code class="language-text">scroll
scroll
scroll
scroll
scroll
scroll
...
</code></pre><p>We may still want periodic updates while scrolling is happening.</p><p><code inline="">throttle</code> lets us process them at a controlled frequency instead of waiting until scrolling stops.</p><hr><h1>Final Summary</h1><pre><code class="language-text">┌────────────────────────────────────────────┐
│              Combine                      │
├──────────────┬─────────────────────────────┤
│ debounce     │ Wait for inactivity         │
│ throttle     │ Limit emission frequency    │
└──────────────┴─────────────────────────────┘
</code></pre><h3>Remember</h3><pre><code class="language-text">debounce  → "Wait until they stop."
throttle  → "Don't let it happen too often."
</code></pre><h3>Typical iOS Examples</h3><pre><code class="language-text">Search typing       → debounce
Text field input    → debounce
API search          → debounce

Scroll events       → throttle
Pan/gesture events  → throttle
High-frequency data → throttle
</code></pre></body></html>