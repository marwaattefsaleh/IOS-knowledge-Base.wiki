<h2 data-start="264" data-end="292"><strong data-start="267" data-end="292">1. What are Generics?</strong></h2>
<p data-start="294" data-end="593">Generics are a powerful feature in Swift that allow you to write flexible, reusable functions, methods, and types that can work with <strong data-start="427" data-end="439">any type</strong>, while maintaining <strong data-start="459" data-end="474">type safety</strong>. Instead of writing multiple versions of the same code for different types, you can use generics to abstract the type.</p>
<p data-start="595" data-end="624"><strong data-start="595" data-end="624">Example: Generic Function</strong></p>
<pre class="overflow-visible!" data-start="625" data-end="797"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">func</span></span><span> </span><span><span class="hljs-title function_">swapValues</span></span><span>&lt;</span><span><span class="hljs-type">T</span></span><span>&gt;(</span><span><span class="hljs-keyword">_</span></span><span> </span><span><span class="hljs-params">a</span></span><span>: </span><span><span class="hljs-keyword">inout</span></span><span> </span><span><span class="hljs-type">T</span></span><span>, </span><span><span class="hljs-keyword">_</span></span><span> </span><span><span class="hljs-params">b</span></span><span>: </span><span><span class="hljs-keyword">inout</span></span><span> </span><span><span class="hljs-type">T</span></span><span>) {
    </span><span><span class="hljs-keyword">let</span></span><span> temp </span><span><span class="hljs-operator">=</span></span><span> a
    a </span><span><span class="hljs-operator">=</span></span><span> b
    b </span><span><span class="hljs-operator">=</span></span><span> temp
}

</span><span><span class="hljs-keyword">var</span></span><span> x </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-number">5</span></span><span>
</span><span><span class="hljs-keyword">var</span></span><span> y </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-number">10</span></span><span>
swapValues(</span><span><span class="hljs-operator">&amp;</span></span><span>x, </span><span><span class="hljs-operator">&amp;</span></span><span>y)
</span><span><span class="hljs-built_in">print</span></span><span>(x, y) </span><span><span class="hljs-comment">// Output: 10 5</span></span><span>
</span></span></code></div></div></pre>
<p data-start="799" data-end="906">Here, <code data-start="805" data-end="808">T</code> is a placeholder for any type. The same function works for <code data-start="868" data-end="873">Int</code>, <code data-start="875" data-end="883">String</code>, or even custom types.</p>
<hr data-start="908" data-end="911">
<h2 data-start="913" data-end="945"><strong data-start="916" data-end="945">2. Generics vs Base Class</strong></h2>
<p data-start="947" data-end="1068">Sometimes developers wonder if they should use <strong data-start="994" data-end="1006">generics</strong> or just <strong data-start="1015" data-end="1044">inherit from a base class</strong>. Here’s the difference:</p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="_tableWrapper_1rjym_13 group flex w-fit flex-col-reverse">
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">


Feature | Generics | Base Class
-- | -- | --
Type Safety | Strong type safety at compile time | Can require casting, less type-safe
Flexibility | Works with any type without knowing it in advance | Limited to the inheritance hierarchy
Performance | No runtime type checks needed | Might require runtime casting
Reusability | Can reuse logic for any type | Reusable only for subclass types




</div></div>
<p data-start="1519" data-end="1547"><strong data-start="1519" data-end="1547">Example using Base Class</strong></p>
<pre class="overflow-visible!" data-start="1548" data-end="1693"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title class_">Animal</span></span><span> {}
</span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title class_">Dog</span></span><span>: </span><span><span class="hljs-title class_">Animal</span></span><span> {}
</span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title class_">Cat</span></span><span>: </span><span><span class="hljs-title class_">Animal</span></span><span> {}

</span><span><span class="hljs-keyword">func</span></span><span> </span><span><span class="hljs-title function_">printAnimalName</span></span><span>(</span><span><span class="hljs-keyword">_</span></span><span> </span><span><span class="hljs-params">animal</span></span><span>: </span><span><span class="hljs-type">Animal</span></span><span>) {
    </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"Animal: <span class="hljs-subst">\(animal)</span></span></span><span>")
}
</span></span></code></div></div></pre>
<p data-start="1694" data-end="1788">Here, all animals must inherit from <code data-start="1730" data-end="1738">Animal</code>. You <strong data-start="1744" data-end="1754">cannot</strong> pass types unrelated to <code data-start="1779" data-end="1787">Animal</code>.</p>
<p data-start="1790" data-end="1816"><strong data-start="1790" data-end="1816">Example using Generics</strong></p>
<pre class="overflow-visible!" data-start="1817" data-end="1892"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">func</span></span><span> </span><span><span class="hljs-title function_">printName</span></span><span>&lt;</span><span><span class="hljs-type">T</span></span><span>&gt;(</span><span><span class="hljs-keyword">_</span></span><span> </span><span><span class="hljs-params">value</span></span><span>: </span><span><span class="hljs-type">T</span></span><span>) {
    </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"Value: <span class="hljs-subst">\(value)</span></span></span><span>")
}
</span></span></code></div></div></pre>
<p data-start="1893" data-end="1964">Now, any type can be passed without being part of a specific hierarchy.</p>
<hr data-start="1966" data-end="1969">
<h2 data-start="1971" data-end="2001"><strong data-start="1974" data-end="2001">3. When to Use Generics</strong></h2>
<ul data-start="2003" data-end="2270">
<li data-start="2003" data-end="2084">
<p data-start="2005" data-end="2084">When you want a <strong data-start="2021" data-end="2051">function, struct, or class</strong> to work with <strong data-start="2065" data-end="2083">multiple types</strong>.</p>
</li>
<li data-start="2085" data-end="2131">
<p data-start="2087" data-end="2131">When you want to <strong data-start="2104" data-end="2130">avoid code duplication</strong>.</p>
</li>
<li data-start="2132" data-end="2199">
<p data-start="2134" data-end="2199">When you want <strong data-start="2148" data-end="2163">type safety</strong> without using <code data-start="2178" data-end="2183">Any</code> or typecasting.</p>
</li>
<li data-start="2200" data-end="2270">
<p data-start="2202" data-end="2270">When designing <strong data-start="2217" data-end="2236">data structures</strong> like Stack, Queue, or LinkedList.</p>
</li>
</ul>
<p data-start="2272" data-end="2298"><strong data-start="2272" data-end="2298">Example: Generic Stack</strong></p>
<pre class="overflow-visible!" data-start="2299" data-end="2655"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">struct</span></span><span> </span><span><span class="hljs-title class_">Stack</span></span><span>&lt;</span><span><span class="hljs-title class_">T</span></span><span>&gt; {
    </span><span><span class="hljs-keyword">private</span></span><span> </span><span><span class="hljs-keyword">var</span></span><span> items: [</span><span><span class="hljs-type">T</span></span><span>] </span><span><span class="hljs-operator">=</span></span><span> []

    </span><span><span class="hljs-keyword">mutating</span></span><span> </span><span><span class="hljs-keyword">func</span></span><span> </span><span><span class="hljs-title function_">push</span></span><span>(</span><span><span class="hljs-keyword">_</span></span><span> </span><span><span class="hljs-params">item</span></span><span>: </span><span><span class="hljs-type">T</span></span><span>) {
        items.append(item)
    }

    </span><span><span class="hljs-keyword">mutating</span></span><span> </span><span><span class="hljs-keyword">func</span></span><span> </span><span><span class="hljs-title function_">pop</span></span><span>() -&gt; </span><span><span class="hljs-type">T</span></span><span>? {
        </span><span><span class="hljs-keyword">return</span></span><span> items.popLast()
    }
}

</span><span><span class="hljs-keyword">var</span></span><span> intStack </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-type">Stack</span></span><span>&lt;</span><span><span class="hljs-type">Int</span></span><span>&gt;()
intStack.push(</span><span><span class="hljs-number">10</span></span><span>)
intStack.push(</span><span><span class="hljs-number">20</span></span><span>)

</span><span><span class="hljs-keyword">var</span></span><span> stringStack </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-type">Stack</span></span><span>&lt;</span><span><span class="hljs-type">String</span></span><span>&gt;()
stringStack.push(</span><span><span class="hljs-string">"Hello"</span></span><span>)
stringStack.push(</span><span><span class="hljs-string">"World"</span></span><span>)
</span></span></code></div></div></pre>
<hr data-start="2657" data-end="2660">
<h2 data-start="2662" data-end="2698"><strong data-start="2665" data-end="2698">4. Benefits of Using Generics</strong></h2>
<ol data-start="2700" data-end="3011">
<li data-start="2700" data-end="2754">
<p data-start="2703" data-end="2754"><strong data-start="2703" data-end="2724">Code Reusability:</strong> Write once, use for any type.</p>
</li>
<li data-start="2755" data-end="2814">
<p data-start="2758" data-end="2814"><strong data-start="2758" data-end="2774">Type Safety:</strong> Avoids runtime type errors and casting.</p>
</li>
<li data-start="2815" data-end="2879">
<p data-start="2818" data-end="2879"><strong data-start="2818" data-end="2834">Flexibility:</strong> Works with any type, including custom types.</p>
</li>
<li data-start="2880" data-end="2943">
<p data-start="2883" data-end="2943"><strong data-start="2883" data-end="2899">Performance:</strong> No runtime checks or type casting required.</p>
</li>
<li data-start="2944" data-end="3011">
<p data-start="2947" data-end="3011"><strong data-start="2947" data-end="2969">Better API Design:</strong> Makes your code more generic and modular.</p>
</li>
</ol>
<hr data-start="3013" data-end="3016">
<h2 data-start="3018" data-end="3058"><strong data-start="3021" data-end="3058">5. How to Write Generics in Swift</strong></h2>
<h3 data-start="3060" data-end="3084"><strong data-start="3064" data-end="3084">Generic Function</strong></h3>
<pre class="overflow-visible!" data-start="3085" data-end="3157"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">func</span></span><span> </span><span><span class="hljs-title function_">genericFunction</span></span><span>&lt;</span><span><span class="hljs-type">T</span></span><span>&gt;(</span><span><span class="hljs-params">value</span></span><span>: </span><span><span class="hljs-type">T</span></span><span>) -&gt; </span><span><span class="hljs-type">T</span></span><span> {
    </span><span><span class="hljs-keyword">return</span></span><span> value
}
</span></span></code></div></div></pre>
<h3 data-start="3159" data-end="3199"><strong data-start="3163" data-end="3199">Generic Type (Class/Struct/Enum)</strong></h3>
<pre class="overflow-visible!" data-start="3200" data-end="3246"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">struct</span></span><span> </span><span><span class="hljs-title class_">Box</span></span><span>&lt;</span><span><span class="hljs-title class_">T</span></span><span>&gt; {
    </span><span><span class="hljs-keyword">var</span></span><span> item: </span><span><span class="hljs-type">T</span></span><span>
}
</span></span></code></div></div></pre>
<h3 data-start="3248" data-end="3275"><strong data-start="3252" data-end="3275">Generic Constraints</strong></h3>
<p data-start="3276" data-end="3360">Sometimes you want a generic type to conform to a <strong data-start="3326" data-end="3338">protocol</strong> or be a <strong data-start="3347" data-end="3359">subclass</strong>:</p>
<pre class="overflow-visible!" data-start="3361" data-end="3585"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">func</span></span><span> </span><span><span class="hljs-title function_">findIndex</span></span><span>&lt;</span><span><span class="hljs-type">T</span></span><span>: </span><span><span class="hljs-type">Equatable</span></span><span>&gt;(</span><span><span class="hljs-params">of</span></span><span> </span><span><span class="hljs-params">valueToFind</span></span><span>: </span><span><span class="hljs-type">T</span></span><span>, </span><span><span class="hljs-params">in</span></span><span> </span><span><span class="hljs-params">array</span></span><span>: [</span><span><span class="hljs-type">T</span></span><span>]) -&gt; </span><span><span class="hljs-type">Int</span></span><span>? {
    </span><span><span class="hljs-keyword">for</span></span><span> (index, value) </span><span><span class="hljs-keyword">in</span></span><span> array.enumerated() {
        </span><span><span class="hljs-keyword">if</span></span><span> value </span><span><span class="hljs-operator">==</span></span><span> valueToFind {
            </span><span><span class="hljs-keyword">return</span></span><span> index
        }
    }
    </span><span><span class="hljs-keyword">return</span></span><span> </span><span><span class="hljs-literal">nil</span></span><span>
}
</span></span></code></div></div></pre>
<p data-start="3586" data-end="3651">Here, <code data-start="3592" data-end="3606">T: Equatable</code> ensures the type can be compared using <code data-start="3646" data-end="3650">==</code>.</p>
<hr data-start="3653" data-end="3656">
<h3 data-start="3658" data-end="3675">✅ <strong data-start="3664" data-end="3675">Summary</strong></h3>
<ul data-start="3676" data-end="3933">
<li data-start="3676" data-end="3721">
<p data-start="3678" data-end="3721">Generics allow reusable and type-safe code.</p>
</li>
<li data-start="3722" data-end="3792">
<p data-start="3724" data-end="3792">They are more flexible and type-safe compared to using base classes.</p>
</li>
<li data-start="3793" data-end="3863">
<p data-start="3795" data-end="3863">Use generics for data structures, reusable functions, and protocols.</p>
</li>
<li data-start="3864" data-end="3933">
<p data-start="3866" data-end="3933">Combine generics with constraints for stronger compile-time safety.</p>
</li>
</ul>
