<html><head></head><body><h1>Combine: <code inline="">zip</code> vs <code inline="">merge</code> vs <code inline="">combineLatest</code></h1><h2>Overview</h2><p>In Combine, <code inline="">zip</code>, <code inline="">merge</code>, and <code inline="">combineLatest</code> are operators used to work with <strong>multiple publishers</strong>, but they differ in how they handle emissions.</p><p>The easiest way to remember them:</p>
Operator | Behavior | Simple Meaning
-- | -- | --
zip | Pairs emissions by position | 1st + 1st, 2nd + 2nd
merge | Forwards emissions from all publishers | Whoever emits → forward it
combineLatest | Combines the latest value from each publisher | Latest + Latest

<hr><h1>Easy Interview Answer</h1><p>If the interviewer asks:</p><blockquote><p><strong>"What's the difference between zip, merge, and combineLatest in Combine?"</strong></p></blockquote><p>A strong answer is:</p><blockquote><p>"<code inline="">zip</code> pairs emissions from multiple publishers by their position. It waits for a value from each publisher and produces a tuple, so the first value is paired with the first value, the second with the second, and so on.</p><p><code inline="">merge</code> doesn't combine the values. It merges multiple publishers with the same output type into one stream and forwards values whenever any publisher emits.</p><p><code inline="">combineLatest</code> combines the latest value from each publisher. After every publisher has emitted at least once, whenever any publisher emits, it produces a new combination using the latest values from all publishers."</p></blockquote><hr><h1>One-Line Memory Trick</h1><pre><code class="language-text">zip            → position
merge          → stream
combineLatest  → latest
</code></pre><p>Or:</p><pre><code class="language-text">zip            → 1st + 1st
merge          → A OR B
combineLatest  → latest A + latest B
</code></pre><hr><h1>Real-World Examples</h1><h2><code inline="">zip</code></h2><p>Use when values have a <strong>one-to-one relationship</strong>:</p><pre><code class="language-text">Request 1 → Response 1
Request 2 → Response 2
Request 3 → Response 3
</code></pre><hr><h2><code inline="">merge</code></h2><p>Use when multiple sources represent the <strong>same kind of event</strong>:</p><pre><code class="language-text">Button A ─┐
          ├──→ User Actions
Button B ─┘
</code></pre><p>For example:</p><pre><code class="language-text">Save
Cancel
Delete
</code></pre><p>all becoming one action stream.</p><hr><h2><code inline="">combineLatest</code></h2><p>Use when you need the <strong>current state of multiple inputs</strong>:</p><pre><code class="language-text">Username ─┐
          ├──→ Is Login Valid?
Password ─┘
</code></pre><p>For example:</p><pre><code class="language-swift">$username
    .combineLatest($password)
    .map { !$0.isEmpty &amp;&amp; !$1.isEmpty }
</code></pre><p>This is very common in reactive form validation.</p><hr><h1>Interview Follow-up</h1><h3>What happens if one publisher emits multiple values before the other?</h3><p>With <code inline="">zip</code>:</p><pre><code class="language-text">A → 1, 2, 3
B → X
</code></pre><p>Output:</p><pre><code class="language-text">(1, X)
</code></pre><p>The remaining values from <code inline="">A</code> wait for future values from <code inline="">B</code>.</p><p>With <code inline="">combineLatest</code>:</p><pre><code class="language-text">A → 1, 2, 3
B → X
</code></pre><p>After <code inline="">B</code> has emitted:</p><pre><code class="language-text">(3, X)
</code></pre><p>because <code inline="">3</code> is the latest value from <code inline="">A</code>.</p><p>This is the key behavioral difference:</p><pre><code class="language-text">zip:
1 ↔ X

combineLatest:
latest A + latest B
</code></pre><hr><h1>Summary</h1><pre><code class="language-text">┌─────────────────────────────────────────────┐
│                  Combine                    │
├─────────────────┬───────────────────────────┤
│ zip             │ Match by position         │
│ merge           │ Forward any emission      │
│ combineLatest   │ Combine latest values     │
└─────────────────┴───────────────────────────┘
</code></pre><h3>Remember</h3><p><strong><code inline="">zip</code> = Pair</strong></p><p><strong><code inline="">merge</code> = Forward</strong></p><p><strong><code inline="">combineLatest</code> = Latest State</strong></p></body></html>