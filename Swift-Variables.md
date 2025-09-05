<h1 data-start="267" data-end="295">Swift Variables in Depth</h1>
<p data-start="297" data-end="560">Swift provides multiple ways to define variables and properties. Understanding the differences between <strong data-start="400" data-end="462">stored variables, computed properties, and lazy properties</strong> (including lazy with computed closure) is essential for writing clean and efficient Swift code.</p>
<hr data-start="562" data-end="565">
<h2 data-start="567" data-end="591">1. Stored Variables</h2>
<p data-start="593" data-end="650">A <strong data-start="595" data-end="614">stored variable</strong> holds a value directly in memory.</p>
<pre class="overflow-visible!" data-start="652" data-end="709"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">var</span></span><span> name: </span><span><span class="hljs-type">String</span></span><span> </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-string">"Marwa"</span></span><span>
</span><span><span class="hljs-keyword">var</span></span><span> age: </span><span><span class="hljs-type">Int</span></span><span> </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-number">28</span></span><span>
</span></span></code></div></div></pre>
<ul data-start="711" data-end="831">
<li data-start="711" data-end="739">
<p data-start="713" data-end="739">Value is kept in memory.</p>
</li>
<li data-start="740" data-end="796">
<p data-start="742" data-end="796">Can be <strong data-start="749" data-end="768">mutable (<code data-start="760" data-end="765">var</code>)</strong> or <strong data-start="772" data-end="793">immutable (<code data-start="785" data-end="790">let</code>)</strong>.</p>
</li>
<li data-start="797" data-end="831">
<p data-start="799" data-end="831">Always initialized before use.</p>
</li>
</ul>
<p data-start="833" data-end="875">✅ <strong data-start="835" data-end="847">Use Case</strong>: For direct data storage.</p>
<hr data-start="877" data-end="880">
<h2 data-start="882" data-end="926">2. Computed Properties (Computed <code data-start="918" data-end="923">var</code>)</h2>
<p data-start="928" data-end="1012">A <strong data-start="930" data-end="951">computed property</strong> does not store data — it <strong data-start="977" data-end="1009">calculates a value on demand</strong>.</p>
<pre class="overflow-visible!" data-start="1014" data-end="1089"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">var</span></span><span> fullName: </span><span><span class="hljs-type">String</span></span><span> {
    </span><span><span class="hljs-keyword">return</span></span><span> </span><span><span class="hljs-string">"<span class="hljs-subst">\(firstName)</span></span></span><span> </span><span><span class="hljs-subst">\(lastName)</span></span><span>"
}
</span></span></code></div></div></pre>
<ul data-start="1091" data-end="1199">
<li data-start="1091" data-end="1150">
<p data-start="1093" data-end="1150">No storage → recalculated <strong data-start="1119" data-end="1147">every time it’s accessed</strong>.</p>
</li>
<li data-start="1151" data-end="1199">
<p data-start="1153" data-end="1199">Can have <strong data-start="1162" data-end="1172">getter</strong> and optional <strong data-start="1186" data-end="1196">setter</strong>:</p>
</li>
</ul>
<pre class="overflow-visible!" data-start="1201" data-end="1305"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">var</span></span><span> rectangleArea: </span><span><span class="hljs-type">Int</span></span><span> {
    </span><span><span class="hljs-keyword">get</span></span><span> { width </span><span><span class="hljs-operator">*</span></span><span> height }
    </span><span><span class="hljs-keyword">set</span></span><span> { width </span><span><span class="hljs-operator">=</span></span><span> newValue </span><span><span class="hljs-operator">/</span></span><span> height }
}
</span></span></code></div></div></pre>
<p data-start="1307" data-end="1368">✅ <strong data-start="1309" data-end="1321">Use Case</strong>: When the value depends on other properties.</p>
<hr data-start="1370" data-end="1373">
<h2 data-start="1375" data-end="1418">3. Lazy Stored Properties (<code data-start="1405" data-end="1415">lazy var</code>)</h2>
<p data-start="1420" data-end="1517">A <strong data-start="1422" data-end="1439">lazy property</strong> is a stored property whose value is <strong data-start="1476" data-end="1514">not created until it is first used</strong>.</p>
<pre class="overflow-visible!" data-start="1519" data-end="1581"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">lazy</span></span><span> </span><span><span class="hljs-keyword">var</span></span><span> imageLoader: </span><span><span class="hljs-type">ImageLoader</span></span><span> </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-type">ImageLoader</span></span><span>()
</span></span></code></div></div></pre>
<ul data-start="1583" data-end="1757">
<li data-start="1583" data-end="1627">
<p data-start="1585" data-end="1627">Must be declared with <code data-start="1607" data-end="1612">var</code> (not <code data-start="1618" data-end="1623">let</code>).</p>
</li>
<li data-start="1628" data-end="1688">
<p data-start="1630" data-end="1688">Initialized <strong data-start="1642" data-end="1655">only once</strong>, the first time it’s accessed.</p>
</li>
<li data-start="1689" data-end="1757">
<p data-start="1691" data-end="1757">Useful for <strong data-start="1702" data-end="1726">expensive operations</strong> or values not always needed.</p>
</li>
</ul>
<p data-start="1759" data-end="1782">Example with closure:</p>
<pre class="overflow-visible!" data-start="1784" data-end="1884"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">lazy</span></span><span> </span><span><span class="hljs-keyword">var</span></span><span> numbers: [</span><span><span class="hljs-type">Int</span></span><span>] </span><span><span class="hljs-operator">=</span></span><span> {
    </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"Initializing..."</span></span><span>)
    </span><span><span class="hljs-keyword">return</span></span><span> [</span><span><span class="hljs-number">1</span></span><span>, </span><span><span class="hljs-number">2</span></span><span>, </span><span><span class="hljs-number">3</span></span><span>, </span><span><span class="hljs-number">4</span></span><span>, </span><span><span class="hljs-number">5</span></span><span>]
}()
</span></span></code></div></div></pre>
<p data-start="1886" data-end="1957">✅ <strong data-start="1888" data-end="1900">Use Case</strong>: For expensive initialization you may not always need.</p>
<hr data-start="1959" data-end="1962">
<h2 data-start="1964" data-end="2019">4. Lazy with Computed Closure vs Computed Property</h2>
<p data-start="2021" data-end="2054">Here’s where confusion happens:</p>
<h3 data-start="2056" data-end="2090"><strong data-start="2060" data-end="2090">Lazy with Computed Closure</strong></h3>
<pre class="overflow-visible!" data-start="2091" data-end="2201"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">lazy</span></span><span> </span><span><span class="hljs-keyword">var</span></span><span> randomNumber: </span><span><span class="hljs-type">Int</span></span><span> </span><span><span class="hljs-operator">=</span></span><span> {
    </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"Generated once"</span></span><span>)
    </span><span><span class="hljs-keyword">return</span></span><span> </span><span><span class="hljs-type">Int</span></span><span>.random(in: </span><span><span class="hljs-number">1</span></span><span><span class="hljs-operator">...</span></span><span><span class="hljs-number">100</span></span><span>)
}()
</span></span></code></div></div></pre>
<ul data-start="2202" data-end="2323">
<li data-start="2202" data-end="2248">
<p data-start="2204" data-end="2248">Value is <strong data-start="2213" data-end="2245">calculated once, then stored</strong>.</p>
</li>
<li data-start="2249" data-end="2323">
<p data-start="2251" data-end="2323">The next time you access <code data-start="2276" data-end="2290">randomNumber</code>, it <strong data-start="2295" data-end="2320">reuses the same value</strong>.</p>
</li>
</ul>
<h3 data-start="2325" data-end="2350"><strong data-start="2329" data-end="2350">Computed Property</strong></h3>
<pre class="overflow-visible!" data-start="2351" data-end="2458"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">var</span></span><span> randomNumber: </span><span><span class="hljs-type">Int</span></span><span> {
    </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"Generated every time"</span></span><span>)
    </span><span><span class="hljs-keyword">return</span></span><span> </span><span><span class="hljs-type">Int</span></span><span>.random(in: </span><span><span class="hljs-number">1</span></span><span><span class="hljs-operator">...</span></span><span><span class="hljs-number">100</span></span><span>)
}
</span></span></code></div></div></pre>
<ul data-start="2459" data-end="2549">
<li data-start="2459" data-end="2514">
<p data-start="2461" data-end="2514">Value is <strong data-start="2470" data-end="2511">recalculated every time you access it</strong>.</p>
</li>
<li data-start="2515" data-end="2549">
<p data-start="2517" data-end="2549">Does <strong data-start="2522" data-end="2535">not store</strong> the result.</p>
</li>
</ul>
<hr data-start="2551" data-end="2554">
<h2 data-start="2556" data-end="2580">5. Comparison Table</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="_tableWrapper_1rjym_13 group flex w-fit flex-col-reverse">
Feature | Lazy Stored Property (lazy var) | Computed Property (var)
-- | -- | --
Storage | Stores value after first access | No storage (always recalculated)
Initialization | Only once, on first access | Every time it’s accessed
Performance | Good for expensive setup | Good for lightweight logic
Mutability | Must be var | Can be let (if only getter)
Example | lazy var data = loadData() | var area: Int { width * height }

</div></div>
<hr data-start="3313" data-end="3316">
<h2 data-start="3318" data-end="3340">6. Best Practices</h2>
<ul data-start="3342" data-end="3681">
<li data-start="3342" data-end="3390">
<p data-start="3344" data-end="3390">Use <strong data-start="3348" data-end="3369">stored properties</strong> for simple values.</p>
</li>
<li data-start="3391" data-end="3460">
<p data-start="3393" data-end="3460">Use <strong data-start="3397" data-end="3420">computed properties</strong> when the value depends on other data.</p>
</li>
<li data-start="3461" data-end="3542">
<p data-start="3463" data-end="3542">Use <strong data-start="3467" data-end="3486">lazy properties</strong> for heavy initialization that may not always be used.</p>
</li>
<li data-start="3543" data-end="3606">
<p data-start="3545" data-end="3606">If you need a value <strong data-start="3565" data-end="3585">once and keep it</strong>, use <strong data-start="3591" data-end="3603">lazy var</strong>.</p>
</li>
<li data-start="3607" data-end="3681">
<p data-start="3609" data-end="3681">If you need a value <strong data-start="3629" data-end="3656">recalculated every time</strong>, use <strong data-start="3662" data-end="3678">computed var</strong>.</p>
</li>
</ul>
<hr data-start="3683" data-end="3686">
<h2 data-start="3688" data-end="3708">7. Real Example</h2>
<pre class="overflow-visible!" data-start="3710" data-end="4119"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift">
struct UserProfile {
    var firstName: String
    var lastName: String
    
    // Computed property
    var fullName: String {
        return "\(firstName) \(lastName)"
    }
    
    // Lazy property with closure (only computed once)
    lazy var profilePicture: UIImage = {
        print("Loading image...")
        return UIImage(named: "\(firstName)_\(lastName).png") ?? UIImage()
    }()
}
</code></div></div></pre>
<p data-start="4121" data-end="4129">Usage:</p>
<pre class="overflow-visible!" data-start="4131" data-end="4403"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">var</span></span><span> user </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-type">UserProfile</span></span><span>(firstName: </span><span><span class="hljs-string">"Marwa"</span></span><span>, lastName: </span><span><span class="hljs-string">"Attef"</span></span><span>)

</span><span><span class="hljs-built_in">print</span></span><span>(user.fullName)        </span><span><span class="hljs-comment">// "Marwa Attef" (recomputed each time)</span></span><span>
</span><span><span class="hljs-built_in">print</span></span><span>(user.profilePicture)  </span><span><span class="hljs-comment">// "Loading image..." (only first time)</span></span><span>
</span><span><span class="hljs-built_in">print</span></span><span>(user.profilePicture)  </span><span><span class="hljs-comment">// No print, reused stored value</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="4405" data-end="4408">
<p data-start="4410" data-end="4505">👉 Now the <strong data-start="4421" data-end="4478">difference between computed lazy var and computed var</strong> should be crystal clear:</p>
<ul data-start="4506" data-end="4621">
<li data-start="4506" data-end="4560">
<p data-start="4508" data-end="4560"><strong data-start="4508" data-end="4533">lazy var with closure</strong> → computed once, stored.</p>
</li>
<li data-start="4561" data-end="4621">
<p data-start="4563" data-end="4621"><strong data-start="4563" data-end="4584">computed property</strong> → computed every time, not stored.</p>
</li>
</ul>
