<h1 data-start="165" data-end="191">Reference Types in Swift</h1>
<p data-start="193" data-end="377">Reference types in Swift are objects stored in the <strong data-start="244" data-end="252">heap</strong>, where variables hold a reference (pointer) to the actual memory location. The primary reference type in Swift is <strong data-start="367" data-end="376">class</strong>.</p>
<hr data-start="379" data-end="382">
<h2 data-start="384" data-end="412">What is a Reference Type?</h2>
<p data-start="414" data-end="538">A reference type allows multiple variables to point to the same object in memory. Changing one reference affects all others.</p>
<pre class="overflow-visible!" data-start="540" data-end="761"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title class_">Person</span></span><span> {
    </span><span><span class="hljs-keyword">var</span></span><span> name: </span><span><span class="hljs-type">String</span></span><span>
    </span><span><span class="hljs-keyword">init</span></span><span>(</span><span><span class="hljs-params">name</span></span><span>: </span><span><span class="hljs-type">String</span></span><span>) {
        </span><span><span class="hljs-keyword">self</span></span><span>.name </span><span><span class="hljs-operator">=</span></span><span> name
    }
}

</span><span><span class="hljs-keyword">var</span></span><span> person1 </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-type">Person</span></span><span>(name: </span><span><span class="hljs-string">"Alice"</span></span><span>)
</span><span><span class="hljs-keyword">var</span></span><span> person2 </span><span><span class="hljs-operator">=</span></span><span> person1
person2.name </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-string">"Bob"</span></span><span>
</span><span><span class="hljs-built_in">print</span></span><span>(person1.name) </span><span><span class="hljs-comment">// Output: Bob</span></span><span>
</span></span></code></div></div></pre>
<blockquote data-start="763" data-end="858">
<p data-start="765" data-end="858">Notice that modifying <code data-start="787" data-end="796">person2</code> also changes <code data-start="810" data-end="819">person1</code> because both point to the same object.</p>
</blockquote>
<hr data-start="860" data-end="863">
<h2 data-start="865" data-end="884">1. Copy Behavior</h2>
<ul data-start="886" data-end="1120">
<li data-start="886" data-end="980">
<p data-start="888" data-end="980">Reference types are <strong data-start="908" data-end="918">shared</strong>: assigning one variable to another points to the same memory.</p>
</li>
<li data-start="981" data-end="1029">
<p data-start="983" data-end="1029">Mutating one reference affects all references.</p>
</li>
<li data-start="1030" data-end="1120">
<p data-start="1032" data-end="1120">Unlike structs (value types), changing a reference type instance affects all references.</p>
</li>
</ul>
<pre class="overflow-visible!" data-start="1122" data-end="1240"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title class_">Counter</span></span><span> {
    </span><span><span class="hljs-keyword">var</span></span><span> count </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-number">0</span></span><span>
}

</span><span><span class="hljs-keyword">let</span></span><span> a </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-type">Counter</span></span><span>()
</span><span><span class="hljs-keyword">let</span></span><span> b </span><span><span class="hljs-operator">=</span></span><span> a
b.count </span><span><span class="hljs-operator">+=</span></span><span> </span><span><span class="hljs-number">1</span></span><span>
</span><span><span class="hljs-built_in">print</span></span><span>(a.count) </span><span><span class="hljs-comment">// Output: 1</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1242" data-end="1245">
<h2 data-start="1247" data-end="1267">2. Deinitializers</h2>
<ul data-start="1269" data-end="1423">
<li data-start="1269" data-end="1347">
<p data-start="1271" data-end="1347">Classes can define a <code data-start="1292" data-end="1300">deinit</code> method, called when the object is deallocated.</p>
</li>
<li data-start="1348" data-end="1423">
<p data-start="1350" data-end="1423">Useful for cleaning up resources like observers, timers, or file handles.</p>
</li>
</ul>
<pre class="overflow-visible!" data-start="1425" data-end="1595"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title class_">FileHandler</span></span><span> {
    </span><span><span class="hljs-keyword">let</span></span><span> fileName: </span><span><span class="hljs-type">String</span></span><span>
    </span><span><span class="hljs-keyword">init</span></span><span>(</span><span><span class="hljs-params">fileName</span></span><span>: </span><span><span class="hljs-type">String</span></span><span>) { </span><span><span class="hljs-keyword">self</span></span><span>.fileName </span><span><span class="hljs-operator">=</span></span><span> fileName }
    </span><span><span class="hljs-keyword">deinit</span></span><span> {
        </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"<span class="hljs-subst">\(fileName)</span></span></span><span> closed")
    }
}
</span></span></code></div></div></pre>
<hr data-start="1597" data-end="1600">
<h2 data-start="1602" data-end="1634">3. Memory Management with ARC</h2>
<p data-start="1636" data-end="1703">Swift uses <strong data-start="1647" data-end="1685">Automatic Reference Counting (ARC)</strong> to manage memory:</p>
<ul data-start="1705" data-end="1885">
<li data-start="1705" data-end="1769">
<p data-start="1707" data-end="1769">ARC tracks how many <strong data-start="1727" data-end="1748">strong references</strong> exist for an object.</p>
</li>
<li data-start="1770" data-end="1832">
<p data-start="1772" data-end="1832">When reference count reaches <code data-start="1801" data-end="1804">0</code>, the object is deallocated.</p>
</li>
<li data-start="1833" data-end="1885">
<p data-start="1835" data-end="1885">ARC <strong data-start="1839" data-end="1849">cannot</strong> detect retain cycles automatically.</p>
</li>
</ul>
<h3 data-start="1887" data-end="1914">Reference Types and ARC</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="_tableWrapper_1rjym_13 group flex w-fit flex-col-reverse">
Reference Type | ARC Effect | Optional? | Typical Use Case
-- | -- | -- | --
strong | Increases reference count | No | Default ownership
weak | Does not increase reference count | Yes | Break retain cycles, optional relationships
unowned | Does not increase reference count | No | When object lifetime is guaranteed

</div></div>
<hr data-start="2320" data-end="2323">
<h2 data-start="2325" data-end="2370">4. Retain Cycles (Strong Reference Cycles)</h2>
<p data-start="2372" data-end="2491">A <strong data-start="2374" data-end="2390">retain cycle</strong> occurs when two objects hold strong references to each other, preventing ARC from deallocating them.</p>
<pre class="overflow-visible!" data-start="2493" data-end="3058"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title class_">Person</span></span><span> {
    </span><span><span class="hljs-keyword">var</span></span><span> name: </span><span><span class="hljs-type">String</span></span><span>
    </span><span><span class="hljs-keyword">var</span></span><span> apartment: </span><span><span class="hljs-type">Apartment</span></span><span>?
    </span><span><span class="hljs-keyword">init</span></span><span>(</span><span><span class="hljs-params">name</span></span><span>: </span><span><span class="hljs-type">String</span></span><span>) { </span><span><span class="hljs-keyword">self</span></span><span>.name </span><span><span class="hljs-operator">=</span></span><span> name }
    </span><span><span class="hljs-keyword">deinit</span></span><span> { </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"<span class="hljs-subst">\(name)</span></span></span><span> is being deallocated") }
}

</span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title class_">Apartment</span></span><span> {
    </span><span><span class="hljs-keyword">var</span></span><span> unit: </span><span><span class="hljs-type">String</span></span><span>
    </span><span><span class="hljs-keyword">var</span></span><span> tenant: </span><span><span class="hljs-type">Person</span></span><span>?
    </span><span><span class="hljs-keyword">init</span></span><span>(</span><span><span class="hljs-params">unit</span></span><span>: </span><span><span class="hljs-type">String</span></span><span>) { </span><span><span class="hljs-keyword">self</span></span><span>.unit </span><span><span class="hljs-operator">=</span></span><span> unit }
    </span><span><span class="hljs-keyword">deinit</span></span><span> { </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"Apartment <span class="hljs-subst">\(unit)</span></span></span><span> is being deallocated") }
}

</span><span><span class="hljs-keyword">var</span></span><span> john: </span><span><span class="hljs-type">Person</span></span><span>? </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-type">Person</span></span><span>(name: </span><span><span class="hljs-string">"John"</span></span><span>)
</span><span><span class="hljs-keyword">var</span></span><span> unit1: </span><span><span class="hljs-type">Apartment</span></span><span>? </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-type">Apartment</span></span><span>(unit: </span><span><span class="hljs-string">"Unit 1"</span></span><span>)

john</span><span><span class="hljs-operator">!</span></span><span>.apartment </span><span><span class="hljs-operator">=</span></span><span> unit1
unit1</span><span><span class="hljs-operator">!</span></span><span>.tenant </span><span><span class="hljs-operator">=</span></span><span> john

john </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-literal">nil</span></span><span>
unit1 </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-literal">nil</span></span><span>
</span><span><span class="hljs-comment">// Neither object is deallocated due to retain cycle</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="3060" data-end="3090">How to Avoid Retain Cycles</h3>
<p data-start="3092" data-end="3164">Use <strong data-start="3096" data-end="3104">weak</strong> or <strong data-start="3108" data-end="3119">unowned</strong> references for one side of the relationship:</p>
<pre class="overflow-visible!" data-start="3166" data-end="3720"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title class_">Person</span></span><span> {
    </span><span><span class="hljs-keyword">var</span></span><span> name: </span><span><span class="hljs-type">String</span></span><span>
    </span><span><span class="hljs-keyword">weak</span></span><span> </span><span><span class="hljs-keyword">var</span></span><span> apartment: </span><span><span class="hljs-type">Apartment</span></span><span>?
    </span><span><span class="hljs-keyword">init</span></span><span>(</span><span><span class="hljs-params">name</span></span><span>: </span><span><span class="hljs-type">String</span></span><span>) { </span><span><span class="hljs-keyword">self</span></span><span>.name </span><span><span class="hljs-operator">=</span></span><span> name }
    </span><span><span class="hljs-keyword">deinit</span></span><span> { </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"<span class="hljs-subst">\(name)</span></span></span><span> is being deallocated") }
}

</span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title class_">Apartment</span></span><span> {
    </span><span><span class="hljs-keyword">var</span></span><span> unit: </span><span><span class="hljs-type">String</span></span><span>
    </span><span><span class="hljs-keyword">var</span></span><span> tenant: </span><span><span class="hljs-type">Person</span></span><span>?
    </span><span><span class="hljs-keyword">init</span></span><span>(</span><span><span class="hljs-params">unit</span></span><span>: </span><span><span class="hljs-type">String</span></span><span>) { </span><span><span class="hljs-keyword">self</span></span><span>.unit </span><span><span class="hljs-operator">=</span></span><span> unit }
    </span><span><span class="hljs-keyword">deinit</span></span><span> { </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-string">"Apartment <span class="hljs-subst">\(unit)</span></span></span><span> is being deallocated") }
}

</span><span><span class="hljs-keyword">var</span></span><span> john: </span><span><span class="hljs-type">Person</span></span><span>? </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-type">Person</span></span><span>(name: </span><span><span class="hljs-string">"John"</span></span><span>)
</span><span><span class="hljs-keyword">var</span></span><span> unit1: </span><span><span class="hljs-type">Apartment</span></span><span>? </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-type">Apartment</span></span><span>(unit: </span><span><span class="hljs-string">"Unit 1"</span></span><span>)

john</span><span><span class="hljs-operator">!</span></span><span>.apartment </span><span><span class="hljs-operator">=</span></span><span> unit1
unit1</span><span><span class="hljs-operator">!</span></span><span>.tenant </span><span><span class="hljs-operator">=</span></span><span> john

john </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-literal">nil</span></span><span>
unit1 </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-literal">nil</span></span><span>
</span><span><span class="hljs-comment">// Both objects deallocated properly</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="3722" data-end="3725">
<h2 data-start="3727" data-end="3761">5. Closures and Reference Types</h2>
<ul data-start="3763" data-end="3898">
<li data-start="3763" data-end="3842">
<p data-start="3765" data-end="3842">Closures capture <strong data-start="3782" data-end="3803">strong references</strong> by default → may create retain cycles.</p>
</li>
<li data-start="3843" data-end="3898">
<p data-start="3845" data-end="3898">Avoid cycles using <code data-start="3864" data-end="3877">[weak self]</code> or <code data-start="3881" data-end="3897">[unowned self]</code>.</p>
</li>
</ul>
<pre class="overflow-visible!" data-start="3900" data-end="4066"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title class_">ViewController</span></span><span> {
    </span><span><span class="hljs-keyword">var</span></span><span> name </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-string">"MainVC"</span></span><span>
    </span><span><span class="hljs-keyword">lazy</span></span><span> </span><span><span class="hljs-keyword">var</span></span><span> printNameClosure: () -&gt; </span><span><span class="hljs-type">Void</span></span><span> </span><span><span class="hljs-operator">=</span></span><span> {
        </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-keyword">self</span></span><span>.name) </span><span><span class="hljs-comment">// strong reference to self</span></span><span>
    }
}
</span></span></code></div></div></pre>
<p data-start="4068" data-end="4092"><strong data-start="4068" data-end="4092">Fix using weak self:</strong></p>
<pre class="overflow-visible!" data-start="4094" data-end="4228"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">lazy</span></span><span> </span><span><span class="hljs-keyword">var</span></span><span> printNameClosure: () -&gt; </span><span><span class="hljs-type">Void</span></span><span> </span><span><span class="hljs-operator">=</span></span><span> { [</span><span><span class="hljs-keyword">weak</span></span><span> </span><span><span class="hljs-keyword">self</span></span><span>] </span><span><span class="hljs-keyword">in</span></span><span>
    </span><span><span class="hljs-keyword">guard</span></span><span> </span><span><span class="hljs-keyword">let</span></span><span> </span><span><span class="hljs-keyword">self</span></span><span> </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-keyword">self</span></span><span> </span><span><span class="hljs-keyword">else</span></span><span> { </span><span><span class="hljs-keyword">return</span></span><span> }
    </span><span><span class="hljs-built_in">print</span></span><span>(</span><span><span class="hljs-keyword">self</span></span><span>.name)
}
</span></span></code></div></div></pre>
<hr data-start="4230" data-end="4233">
<h2 data-start="4235" data-end="4271">6. When to Prefer Reference Types</h2>
<ul data-start="4273" data-end="4492">
<li data-start="4273" data-end="4363">
<p data-start="4275" data-end="4363"><strong data-start="4275" data-end="4299">Shared mutable state</strong>: Multiple references need to access and modify the same object.</p>
</li>
<li data-start="4364" data-end="4418">
<p data-start="4366" data-end="4418"><strong data-start="4366" data-end="4381">Inheritance</strong>: Classes can subclass other classes.</p>
</li>
<li data-start="4419" data-end="4492">
<p data-start="4421" data-end="4492"><strong data-start="4421" data-end="4444">Lifetime management</strong>: When deinitialization or cleanup is important.</p>
</li>
</ul>
<hr data-start="4494" data-end="4497">
<h2 data-start="4499" data-end="4518">7. Thread Safety</h2>
<ul data-start="4520" data-end="4730">
<li data-start="4520" data-end="4573">
<p data-start="4522" data-end="4573">Reference types are <strong data-start="4542" data-end="4561">not thread-safe</strong> by default.</p>
</li>
<li data-start="4574" data-end="4655">
<p data-start="4576" data-end="4655">Mutating the same instance from multiple threads can cause <strong data-start="4635" data-end="4654">race conditions</strong>.</p>
</li>
<li data-start="4656" data-end="4730">
<p data-start="4658" data-end="4730">Use <strong data-start="4662" data-end="4679">DispatchQueue</strong>, <strong data-start="4681" data-end="4691">actors</strong>, or <strong data-start="4696" data-end="4705">locks</strong> to ensure thread safety.</p>
</li>
</ul>
<hr data-start="4732" data-end="4735">
<h2 data-start="4737" data-end="4769">8. Performance Considerations</h2>
<ul data-start="4771" data-end="4957">
<li data-start="4771" data-end="4865">
<p data-start="4773" data-end="4865">Reference types are allocated on the <strong data-start="4810" data-end="4818">heap</strong>, slightly slower than stack-based value types.</p>
</li>
<li data-start="4866" data-end="4957">
<p data-start="4868" data-end="4957">Passing references is <strong data-start="4890" data-end="4899">cheap</strong>, but modifying them may cause <strong data-start="4930" data-end="4956">side effects elsewhere</strong>.</p>
</li>
</ul>
<hr data-start="4959" data-end="4962">
<h2 data-start="4964" data-end="4974">Summary</h2>
<ul data-start="4976" data-end="5385">
<li data-start="4976" data-end="5040">
<p data-start="4978" data-end="5040">Reference types are stored in the heap and managed by <strong data-start="5032" data-end="5039">ARC</strong>.</p>
</li>
<li data-start="5041" data-end="5145">
<p data-start="5043" data-end="5145"><strong data-start="5043" data-end="5064">Strong references</strong> increase the reference count; <strong data-start="5095" data-end="5103">weak</strong> and <strong data-start="5108" data-end="5119">unowned</strong> help avoid retain cycles.</p>
</li>
<li data-start="5146" data-end="5230">
<p data-start="5148" data-end="5230">Always check for retain cycles in <strong data-start="5182" data-end="5194">closures</strong> or <strong data-start="5198" data-end="5229">bidirectional relationships</strong>.</p>
</li>
<li data-start="5231" data-end="5319">
<p data-start="5233" data-end="5319">Prefer reference types for <strong data-start="5260" data-end="5276">shared state</strong>, <strong data-start="5278" data-end="5293">inheritance</strong>, or <strong data-start="5298" data-end="5318">deinitialization</strong>.</p>
</li>
<li data-start="5320" data-end="5385">
<p data-start="5322" data-end="5385">Be mindful of <strong data-start="5336" data-end="5353">thread safety</strong> and <strong data-start="5358" data-end="5384">performance trade-offs</strong>.</p></li></ul>