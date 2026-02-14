<h1 data-start="234" data-end="278">Codable, Encodable, and Decodable in Swift</h1>
<h2 data-start="280" data-end="291">Overview</h2>
<p data-start="293" data-end="456">Swift provides three closely related protocols for converting data between <strong data-start="368" data-end="383">Swift types</strong> and <strong data-start="388" data-end="416">external representations</strong> such as JSON, Plist, or binary formats:</p>
<ul data-start="458" data-end="625">
<li data-start="458" data-end="514">
<p data-start="460" data-end="514"><code data-start="460" data-end="471">Encodable</code> → Convert Swift types <strong data-start="494" data-end="500">to</strong> external data</p>
</li>
<li data-start="515" data-end="573">
<p data-start="517" data-end="573"><code data-start="517" data-end="528">Decodable</code> → Convert external data <strong data-start="553" data-end="561">into</strong> Swift types</p>
</li>
<li data-start="574" data-end="625">
<p data-start="576" data-end="625"><code data-start="576" data-end="585">Codable</code> → Typealias for <code data-start="602" data-end="625">Encodable &amp; Decodable</code></p>
</li>
</ul>
<pre class="overflow-visible! px-0!" data-start="627" data-end="681"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">typealias</span></span><span> </span><span><span class="hljs-type">Codable</span></span><span> </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-type">Encodable</span></span><span> &amp; </span><span><span class="hljs-type">Decodable</span></span><span>
</span></span></code></div></div></pre>
<p data-start="683" data-end="788">These protocols are heavily used in <strong data-start="719" data-end="733">networking</strong>, <strong data-start="735" data-end="750">persistence</strong>, and <strong data-start="756" data-end="787">inter-process communication</strong>.</p>
<hr data-start="790" data-end="793">
<h2 data-start="795" data-end="816">Why Codable Exists</h2>
<p data-start="818" data-end="857">Before Swift 4, JSON parsing relied on:</p>
<ul data-start="858" data-end="950">
<li data-start="858" data-end="885">
<p data-start="860" data-end="885">Manual dictionary parsing</p>
</li>
<li data-start="886" data-end="908">
<p data-start="888" data-end="908">Objective-C bridging</p>
</li>
<li data-start="909" data-end="950">
<p data-start="911" data-end="950">Third-party libraries (e.g. SwiftyJSON)</p>
</li>
</ul>
<p data-start="952" data-end="961">Problems:</p>
<ul data-start="962" data-end="1004">
<li data-start="962" data-end="975">
<p data-start="964" data-end="975">Error-prone</p>
</li>
<li data-start="976" data-end="985">
<p data-start="978" data-end="985">Verbose</p>
</li>
<li data-start="986" data-end="1004">
<p data-start="988" data-end="1004">Weak type safety</p>
</li>
</ul>
<p data-start="1006" data-end="1031"><code data-start="1006" data-end="1015">Codable</code> solves this by:</p>
<ul data-start="1032" data-end="1134">
<li data-start="1032" data-end="1057">
<p data-start="1034" data-end="1057">Leveraging the compiler</p>
</li>
<li data-start="1058" data-end="1083">
<p data-start="1060" data-end="1083">Enforcing strong typing</p>
</li>
<li data-start="1084" data-end="1134">
<p data-start="1086" data-end="1134">Generating encoding/decoding logic automatically</p>
</li>
</ul>
<hr data-start="1136" data-end="1139">
<h2 data-start="1141" data-end="1153">Encodable</h2>
<h3 data-start="1155" data-end="1169">Definition</h3>
<p data-start="1171" data-end="1247"><code data-start="1171" data-end="1182">Encodable</code> allows a type to be <strong data-start="1203" data-end="1214">encoded</strong> into an external representation.</p>
<pre class="overflow-visible! px-0!" data-start="1249" data-end="1328"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">protocol</span></span><span> </span><span><span class="hljs-title class_">Encodable</span></span><span> {
    </span><span><span class="hljs-keyword">func</span></span><span> </span><span><span class="hljs-title function_">encode</span></span><span>(</span><span><span class="hljs-params">to</span></span><span> </span><span><span class="hljs-params">encoder</span></span><span>: </span><span><span class="hljs-type">Encoder</span></span><span>) </span><span><span class="hljs-keyword">throws</span></span><span>
}
</span></span></code></div></div></pre>
<h3 data-start="1330" data-end="1341">Example</h3>
<pre class="overflow-visible! px-0!" data-start="1343" data-end="1419"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">struct</span></span><span> </span><span><span class="hljs-title class_">User</span></span><span>: </span><span><span class="hljs-title class_ inherited__">Encodable</span></span><span> {
    </span><span><span class="hljs-keyword">let</span></span><span> id: </span><span><span class="hljs-type">Int</span></span><span>
    </span><span><span class="hljs-keyword">let</span></span><span> name: </span><span><span class="hljs-type">String</span></span><span>
}
</span></span></code></div></div></pre>
<p data-start="1421" data-end="1438">Encoding to JSON:</p>
<pre class="overflow-visible! px-0!" data-start="1440" data-end="1532"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">let</span></span><span> user </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-type">User</span></span><span>(id: </span><span><span class="hljs-number">1</span></span><span>, name: </span><span><span class="hljs-string">"Ahmed"</span></span><span>)
</span><span><span class="hljs-keyword">let</span></span><span> data </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-keyword">try</span></span><span> </span><span><span class="hljs-type">JSONEncoder</span></span><span>().encode(user)
</span></span></code></div></div></pre>
<hr data-start="1534" data-end="1537">
<h2 data-start="1539" data-end="1551">Decodable</h2>
<h3 data-start="1553" data-end="1567">Definition</h3>
<p data-start="1569" data-end="1636"><code data-start="1569" data-end="1580">Decodable</code> allows a type to be <strong data-start="1601" data-end="1635">initialized from external data</strong>.</p>
<pre class="overflow-visible! px-0!" data-start="1638" data-end="1712"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">protocol</span></span><span> </span><span><span class="hljs-title class_">Decodable</span></span><span> {
    </span><span><span class="hljs-keyword">init</span></span><span>(</span><span><span class="hljs-params">from</span></span><span> </span><span><span class="hljs-params">decoder</span></span><span>: </span><span><span class="hljs-type">Decoder</span></span><span>) </span><span><span class="hljs-keyword">throws</span></span><span>
}
</span></span></code></div></div></pre>
<h3 data-start="1714" data-end="1725">Example</h3>
<pre class="overflow-visible! px-0!" data-start="1727" data-end="1803"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">struct</span></span><span> </span><span><span class="hljs-title class_">User</span></span><span>: </span><span><span class="hljs-title class_ inherited__">Decodable</span></span><span> {
    </span><span><span class="hljs-keyword">let</span></span><span> id: </span><span><span class="hljs-type">Int</span></span><span>
    </span><span><span class="hljs-keyword">let</span></span><span> name: </span><span><span class="hljs-type">String</span></span><span>
}
</span></span></code></div></div></pre>
<p data-start="1805" data-end="1824">Decoding from JSON:</p>
<pre class="overflow-visible! px-0!" data-start="1826" data-end="1917"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">let</span></span><span> data </span><span><span class="hljs-operator">=</span></span><span> jsonData
</span><span><span class="hljs-keyword">let</span></span><span> user </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-keyword">try</span></span><span> </span><span><span class="hljs-type">JSONDecoder</span></span><span>().decode(</span><span><span class="hljs-type">User</span></span><span>.</span><span><span class="hljs-keyword">self</span></span><span>, from: data)
</span></span></code></div></div></pre>
<hr data-start="1919" data-end="1922">
<h2 data-start="1924" data-end="1934">Codable</h2>
<h3 data-start="1936" data-end="1950">Definition</h3>
<pre class="overflow-visible! px-0!" data-start="1952" data-end="2026"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">struct</span></span><span> </span><span><span class="hljs-title class_">User</span></span><span>: </span><span><span class="hljs-title class_ inherited__">Codable</span></span><span> {
    </span><span><span class="hljs-keyword">let</span></span><span> id: </span><span><span class="hljs-type">Int</span></span><span>
    </span><span><span class="hljs-keyword">let</span></span><span> name: </span><span><span class="hljs-type">String</span></span><span>
}
</span></span></code></div></div></pre>
<ul data-start="2028" data-end="2119">
<li data-start="2028" data-end="2077">
<p data-start="2030" data-end="2077">Compiler synthesizes both encoding and decoding</p>
</li>
<li data-start="2078" data-end="2119">
<p data-start="2080" data-end="2119">Works if <strong data-start="2089" data-end="2107">all properties</strong> are Codable</p>
</li>
</ul>
<hr data-start="2121" data-end="2124">
<h2 data-start="2126" data-end="2157">How Compiler Synthesis Works</h2>
<p data-start="2159" data-end="2189">Swift automatically generates:</p>
<ul data-start="2190" data-end="2241">
<li data-start="2190" data-end="2209">
<p data-start="2192" data-end="2209"><code data-start="2192" data-end="2204">CodingKeys</code> enum</p>
</li>
<li data-start="2210" data-end="2225">
<p data-start="2212" data-end="2225"><code data-start="2212" data-end="2225">encode(to:)</code></p>
</li>
<li data-start="2226" data-end="2241">
<p data-start="2228" data-end="2241"><code data-start="2228" data-end="2241">init(from:)</code></p>
</li>
</ul>
<p data-start="2243" data-end="2255"><strong data-start="2243" data-end="2254">Only if</strong>:</p>
<ul data-start="2256" data-end="2332">
<li data-start="2256" data-end="2298">
<p data-start="2258" data-end="2298">All stored properties conform to Codable</p>
</li>
<li data-start="2299" data-end="2332">
<p data-start="2301" data-end="2332">No custom implementation exists</p>
</li>
</ul>
<hr data-start="2334" data-end="2337">
<h2 data-start="2339" data-end="2352">CodingKeys</h2>
<h3 data-start="2354" data-end="2374">Default Behavior</h3>
<p data-start="2376" data-end="2417">Property names map directly to JSON keys.</p>
<pre class="overflow-visible! px-0!" data-start="2419" data-end="2463"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"id"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">1</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"name"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Ahmed"</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="2465" data-end="2483">Custom Mapping</h3>
<pre class="overflow-visible! px-0!" data-start="2485" data-end="2663"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">struct</span></span><span> </span><span><span class="hljs-title class_">User</span></span><span>: </span><span><span class="hljs-title class_ inherited__">Codable</span></span><span> {
    </span><span><span class="hljs-keyword">let</span></span><span> id: </span><span><span class="hljs-type">Int</span></span><span>
    </span><span><span class="hljs-keyword">let</span></span><span> fullName: </span><span><span class="hljs-type">String</span></span><span>

    </span><span><span class="hljs-keyword">enum</span></span><span> </span><span><span class="hljs-title class_">CodingKeys</span></span><span>: </span><span><span class="hljs-title class_ inherited__">String</span></span><span>, </span><span><span class="hljs-title class_ inherited__">CodingKey</span></span><span> {
        </span><span><span class="hljs-keyword">case</span></span><span> id
        </span><span><span class="hljs-keyword">case</span></span><span> fullName </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-string">"full_name"</span></span><span>
    }
}
</span></span></code></div></div></pre>
<hr data-start="2665" data-end="2668">
<h2 data-start="2670" data-end="2686">Nested Models</h2>
<pre class="overflow-visible! px-0!" data-start="2688" data-end="2768"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"id"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">1</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"profile"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>
    </span><span><span class="hljs-attr">"age"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">30</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"city"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Cairo"</span></span><span>
  </span><span><span class="hljs-punctuation">}</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<pre class="overflow-visible! px-0!" data-start="2770" data-end="2915"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">struct</span></span><span> </span><span><span class="hljs-title class_">User</span></span><span>: </span><span><span class="hljs-title class_ inherited__">Codable</span></span><span> {
    </span><span><span class="hljs-keyword">let</span></span><span> id: </span><span><span class="hljs-type">Int</span></span><span>
    </span><span><span class="hljs-keyword">let</span></span><span> profile: </span><span><span class="hljs-type">Profile</span></span><span>
}

</span><span><span class="hljs-keyword">struct</span></span><span> </span><span><span class="hljs-title class_">Profile</span></span><span>: </span><span><span class="hljs-title class_ inherited__">Codable</span></span><span> {
    </span><span><span class="hljs-keyword">let</span></span><span> age: </span><span><span class="hljs-type">Int</span></span><span>
    </span><span><span class="hljs-keyword">let</span></span><span> city: </span><span><span class="hljs-type">String</span></span><span>
}
</span></span></code></div></div></pre>
<hr data-start="2917" data-end="2920">
<h2 data-start="2922" data-end="2944">Optional Properties</h2>
<pre class="overflow-visible! px-0!" data-start="2946" data-end="3025"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">struct</span></span><span> </span><span><span class="hljs-title class_">User</span></span><span>: </span><span><span class="hljs-title class_ inherited__">Codable</span></span><span> {
    </span><span><span class="hljs-keyword">let</span></span><span> id: </span><span><span class="hljs-type">Int</span></span><span>
    </span><span><span class="hljs-keyword">let</span></span><span> nickname: </span><span><span class="hljs-type">String</span></span><span>?
}
</span></span></code></div></div></pre>
<ul data-start="3027" data-end="3069">
<li data-start="3027" data-end="3049">
<p data-start="3029" data-end="3049">Missing keys → <code data-start="3044" data-end="3049">nil</code></p>
</li>
<li data-start="3050" data-end="3069">
<p data-start="3052" data-end="3069">No decoding error</p>
</li>
</ul>
<hr data-start="3071" data-end="3074">
<h2 data-start="3076" data-end="3100">Custom Decoding Logic</h2>
<p data-start="3102" data-end="3111">Use when:</p>
<ul data-start="3112" data-end="3178">
<li data-start="3112" data-end="3133">
<p data-start="3114" data-end="3133">Transforming values</p>
</li>
<li data-start="3134" data-end="3157">
<p data-start="3136" data-end="3157">Handling invalid data</p>
</li>
<li data-start="3158" data-end="3178">
<p data-start="3160" data-end="3178">Providing defaults</p>
</li>
</ul>
<pre class="overflow-visible! px-0!" data-start="3180" data-end="3617"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">struct</span></span><span> </span><span><span class="hljs-title class_">User</span></span><span>: </span><span><span class="hljs-title class_ inherited__">Decodable</span></span><span> {
    </span><span><span class="hljs-keyword">let</span></span><span> id: </span><span><span class="hljs-type">Int</span></span><span>
    </span><span><span class="hljs-keyword">let</span></span><span> isActive: </span><span><span class="hljs-type">Bool</span></span><span>

    </span><span><span class="hljs-keyword">enum</span></span><span> </span><span><span class="hljs-title class_">CodingKeys</span></span><span>: </span><span><span class="hljs-title class_ inherited__">String</span></span><span>, </span><span><span class="hljs-title class_ inherited__">CodingKey</span></span><span> {
        </span><span><span class="hljs-keyword">case</span></span><span> id
        </span><span><span class="hljs-keyword">case</span></span><span> isActive </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-string">"is_active"</span></span><span>
    }

    </span><span><span class="hljs-keyword">init</span></span><span>(</span><span><span class="hljs-params">from</span></span><span> </span><span><span class="hljs-params">decoder</span></span><span>: </span><span><span class="hljs-type">Decoder</span></span><span>) </span><span><span class="hljs-keyword">throws</span></span><span> {
        </span><span><span class="hljs-keyword">let</span></span><span> container </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-keyword">try</span></span><span> decoder.container(keyedBy: </span><span><span class="hljs-type">CodingKeys</span></span><span>.</span><span><span class="hljs-keyword">self</span></span><span>)
        id </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-keyword">try</span></span><span> container.decode(</span><span><span class="hljs-type">Int</span></span><span>.</span><span><span class="hljs-keyword">self</span></span><span>, forKey: .id)
        isActive </span><span><span class="hljs-operator">=</span></span><span> (</span><span><span class="hljs-keyword">try?</span></span><span> container.decode(</span><span><span class="hljs-type">Bool</span></span><span>.</span><span><span class="hljs-keyword">self</span></span><span>, forKey: .isActive)) </span><span><span class="hljs-operator">??</span></span><span> </span><span><span class="hljs-literal">false</span></span><span>
    }
}
</span></span></code></div></div></pre>
<hr data-start="3619" data-end="3622">
<h2 data-start="3624" data-end="3648">Custom Encoding Logic</h2>
<pre class="overflow-visible! px-0!" data-start="3650" data-end="4004"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">struct</span></span><span> </span><span><span class="hljs-title class_">User</span></span><span>: </span><span><span class="hljs-title class_ inherited__">Encodable</span></span><span> {
    </span><span><span class="hljs-keyword">let</span></span><span> id: </span><span><span class="hljs-type">Int</span></span><span>
    </span><span><span class="hljs-keyword">let</span></span><span> password: </span><span><span class="hljs-type">String</span></span><span>

    </span><span><span class="hljs-keyword">enum</span></span><span> </span><span><span class="hljs-title class_">CodingKeys</span></span><span>: </span><span><span class="hljs-title class_ inherited__">String</span></span><span>, </span><span><span class="hljs-title class_ inherited__">CodingKey</span></span><span> {
        </span><span><span class="hljs-keyword">case</span></span><span> id
    }

    </span><span><span class="hljs-keyword">func</span></span><span> </span><span><span class="hljs-title function_">encode</span></span><span>(</span><span><span class="hljs-params">to</span></span><span> </span><span><span class="hljs-params">encoder</span></span><span>: </span><span><span class="hljs-type">Encoder</span></span><span>) </span><span><span class="hljs-keyword">throws</span></span><span> {
        </span><span><span class="hljs-keyword">var</span></span><span> container </span><span><span class="hljs-operator">=</span></span><span> encoder.container(keyedBy: </span><span><span class="hljs-type">CodingKeys</span></span><span>.</span><span><span class="hljs-keyword">self</span></span><span>)
        </span><span><span class="hljs-keyword">try</span></span><span> container.encode(id, forKey: .id)
        </span><span><span class="hljs-comment">// password intentionally excluded</span></span><span>
    }
}
</span></span></code></div></div></pre>
<hr data-start="4006" data-end="4009">
<h2 data-start="4011" data-end="4041">Keyed vs Unkeyed Containers</h2>
<h3 data-start="4043" data-end="4079">Keyed (Dictionary / JSON Object)</h3>
<pre class="overflow-visible! px-0!" data-start="4081" data-end="4137"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span>decoder.container(keyedBy: </span><span><span class="hljs-type">CodingKeys</span></span><span>.</span><span><span class="hljs-keyword">self</span></span><span>)
</span></span></code></div></div></pre>
<h3 data-start="4139" data-end="4158">Unkeyed (Array)</h3>
<pre class="overflow-visible! px-0!" data-start="4160" data-end="4199"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span>decoder.unkeyedContainer()
</span></span></code></div></div></pre>
<p data-start="4201" data-end="4237">Used when decoding arrays of values.</p>
<hr data-start="4239" data-end="4242">
<h2 data-start="4244" data-end="4266">Decoding Strategies</h2>
<h3 data-start="4268" data-end="4285">Date Decoding</h3>
<pre class="overflow-visible! px-0!" data-start="4287" data-end="4339"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span>decoder.dateDecodingStrategy </span><span><span class="hljs-operator">=</span></span><span> .iso8601
</span></span></code></div></div></pre>
<h3 data-start="4341" data-end="4366">Key Decoding Strategy</h3>
<pre class="overflow-visible! px-0!" data-start="4368" data-end="4432"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span>decoder.keyDecodingStrategy </span><span><span class="hljs-operator">=</span></span><span> .convertFromSnakeCase
</span></span></code></div></div></pre>
<hr data-start="4434" data-end="4437">
<h2 data-start="4439" data-end="4456">Error Handling</h2>
<p data-start="4458" data-end="4481">Common decoding errors:</p>
<ul data-start="4483" data-end="4551">
<li data-start="4483" data-end="4498">
<p data-start="4485" data-end="4498"><code data-start="4485" data-end="4498">keyNotFound</code></p>
</li>
<li data-start="4499" data-end="4515">
<p data-start="4501" data-end="4515"><code data-start="4501" data-end="4515">typeMismatch</code></p>
</li>
<li data-start="4516" data-end="4533">
<p data-start="4518" data-end="4533"><code data-start="4518" data-end="4533">valueNotFound</code></p>
</li>
<li data-start="4534" data-end="4551">
<p data-start="4536" data-end="4551"><code data-start="4536" data-end="4551">dataCorrupted</code></p>
</li>
</ul>
<pre class="overflow-visible! px-0!" data-start="4553" data-end="4656"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">do</span></span><span> {
    </span><span><span class="hljs-keyword">let</span></span><span> user </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-keyword">try</span></span><span> decoder.decode(</span><span><span class="hljs-type">User</span></span><span>.</span><span><span class="hljs-keyword">self</span></span><span>, from: data)
} </span><span><span class="hljs-keyword">catch</span></span><span> {
    </span><span><span class="hljs-built_in">print</span></span><span>(error)
}
</span></span></code></div></div></pre>
<hr data-start="4658" data-end="4661">
<h2 data-start="4663" data-end="4689">Codable and Inheritance</h2>
<h3 data-start="4691" data-end="4702">Classes</h3>
<ul data-start="4704" data-end="4763">
<li data-start="4704" data-end="4735">
<p data-start="4706" data-end="4735">Must call <code data-start="4716" data-end="4735">super.init(from:)</code></p>
</li>
<li data-start="4736" data-end="4763">
<p data-start="4738" data-end="4763">More complex than structs</p>
</li>
</ul>
<pre class="overflow-visible! px-0!" data-start="4765" data-end="4860"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift"><span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title class_">Base</span></span><span>: </span><span><span class="hljs-title class_ inherited__">Codable</span></span><span> {
    </span><span><span class="hljs-keyword">let</span></span><span> id: </span><span><span class="hljs-type">Int</span></span><span>
}

</span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title class_">User</span></span><span>: </span><span><span class="hljs-title class_ inherited__">Base</span></span><span> {
    </span><span><span class="hljs-keyword">let</span></span><span> name: </span><span><span class="hljs-type">String</span></span><span>
}
</span></span></code></div></div></pre>
<h3 data-start="4862" data-end="4879">Interview Tip</h3>
<p data-start="4880" data-end="4946">👉 Prefer <strong data-start="4890" data-end="4901">structs</strong> with Codable unless inheritance is required.</p>
<hr data-start="4948" data-end="4951">
<h2 data-start="4953" data-end="4975">Codable vs NSCoding</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Codable | NSCoding
-- | --
Swift-native | Objective-C based
Type-safe | Less safe
Compiler-generated | Manual
Preferred | Legacy

</div></div>
<hr data-start="5137" data-end="5140">
<h2 data-start="5142" data-end="5171">Performance Considerations</h2>
<ul data-start="5173" data-end="5343">
<li data-start="5173" data-end="5215">
<p data-start="5175" data-end="5215">Codable is <strong data-start="5186" data-end="5215">fast enough for most apps</strong></p>
</li>
<li data-start="5216" data-end="5264">
<p data-start="5218" data-end="5264">Manual decoding may be faster in extreme cases</p>
</li>
<li data-start="5265" data-end="5307">
<p data-start="5267" data-end="5307">Avoid unnecessary <code data-start="5285" data-end="5295">Array(x)</code> conversions</p>
</li>
<li data-start="5308" data-end="5343">
<p data-start="5310" data-end="5343">Reuse <code data-start="5316" data-end="5329">JSONDecoder</code> when possible</p>
</li>
</ul>
<hr data-start="5345" data-end="5348">
<h2 data-start="5350" data-end="5389">Common Interview Questions &amp; Answers</h2>
<h3 data-start="5391" data-end="5452">Q1: Difference between Codable, Encodable, and Decodable?</h3>
<p data-start="5453" data-end="5466"><strong data-start="5453" data-end="5464">Answer:</strong></p>
<ul data-start="5467" data-end="5555">
<li data-start="5467" data-end="5502">
<p data-start="5469" data-end="5502">Encodable → encode Swift → data</p>
</li>
<li data-start="5503" data-end="5538">
<p data-start="5505" data-end="5538">Decodable → decode data → Swift</p>
</li>
<li data-start="5539" data-end="5555">
<p data-start="5541" data-end="5555">Codable → both</p>
</li>
</ul>
<hr data-start="5557" data-end="5560">
<h3 data-start="5562" data-end="5616">Q2: When does compiler fail to synthesize Codable?</h3>
<p data-start="5617" data-end="5628"><strong data-start="5617" data-end="5628">Answer:</strong></p>
<ul data-start="5629" data-end="5707">
<li data-start="5629" data-end="5651">
<p data-start="5631" data-end="5651">Non-Codable property</p>
</li>
<li data-start="5652" data-end="5672">
<p data-start="5654" data-end="5672">Custom init exists</p>
</li>
<li data-start="5673" data-end="5707">
<p data-start="5675" data-end="5707">Custom encode/decode implemented</p>
</li>
</ul>
<hr data-start="5709" data-end="5712">
<h3 data-start="5714" data-end="5754">Q3: How to handle missing JSON keys?</h3>
<p data-start="5755" data-end="5766"><strong data-start="5755" data-end="5766">Answer:</strong></p>
<ul data-start="5767" data-end="5835">
<li data-start="5767" data-end="5792">
<p data-start="5769" data-end="5792">Use optional properties</p>
</li>
<li data-start="5793" data-end="5835">
<p data-start="5795" data-end="5835">Or provide default values in custom init</p>
</li>
</ul>
<hr data-start="5837" data-end="5840">
<h3 data-start="5842" data-end="5875">Q4: How to ignore a property?</h3>
<p data-start="5876" data-end="5887"><strong data-start="5876" data-end="5887">Answer:</strong></p>
<ul data-start="5888" data-end="5918">
<li data-start="5888" data-end="5918">
<p data-start="5890" data-end="5918">Exclude it from <code data-start="5906" data-end="5918">CodingKeys</code></p>
</li>
</ul>
<hr data-start="5920" data-end="5923">
<h3 data-start="5925" data-end="5959">Q5: Codable with polymorphism?</h3>
<p data-start="5960" data-end="5971"><strong data-start="5960" data-end="5971">Answer:</strong></p>
<ul data-start="5972" data-end="6051">
<li data-start="5972" data-end="6006">
<p data-start="5974" data-end="6006">Use enums with associated values</p>
</li>
<li data-start="6007" data-end="6051">
<p data-start="6009" data-end="6051">Or manual decoding with type discriminator</p>
</li>
</ul>
<hr data-start="6053" data-end="6056">
<h3 data-start="6058" data-end="6099">Q6: Codable vs third-party libraries?</h3>
<p data-start="6100" data-end="6111"><strong data-start="6100" data-end="6111">Answer:</strong></p>
<ul data-start="6112" data-end="6165">
<li data-start="6112" data-end="6131">
<p data-start="6114" data-end="6131">Codable preferred</p>
</li>
<li data-start="6132" data-end="6165">
<p data-start="6134" data-end="6165">Third-party only for edge cases</p>
</li>
</ul>
<hr data-start="6167" data-end="6170">
<h3 data-start="6172" data-end="6220">Q7: Does Codable work with CoreData / Realm?</h3>
<p data-start="6221" data-end="6232"><strong data-start="6221" data-end="6232">Answer:</strong></p>
<ul data-start="6233" data-end="6299">
<li data-start="6233" data-end="6257">
<p data-start="6235" data-end="6257">Yes, via mapping layer</p>
</li>
<li data-start="6258" data-end="6299">
<p data-start="6260" data-end="6299">Entities themselves usually not Codable</p>
</li>
</ul>
<hr data-start="6301" data-end="6304">
<h2 data-start="6306" data-end="6323">Best Practices</h2>
<ul data-start="6325" data-end="6508">
<li data-start="6325" data-end="6354">
<p data-start="6327" data-end="6354">Prefer <code data-start="6334" data-end="6342">struct</code> + <code data-start="6345" data-end="6354">Codable</code></p>
</li>
<li data-start="6355" data-end="6397">
<p data-start="6357" data-end="6397">Use <code data-start="6361" data-end="6383">convertFromSnakeCase</code> when possible</p>
</li>
<li data-start="6398" data-end="6433">
<p data-start="6400" data-end="6433">Handle decoding errors explicitly</p>
</li>
<li data-start="6434" data-end="6451">
<p data-start="6436" data-end="6451">Avoid force-try</p>
</li>
<li data-start="6452" data-end="6508">
<p data-start="6454" data-end="6508">Separate DTOs from domain models in clean architecture</p>
</li>
</ul>
<hr data-start="6510" data-end="6513">
<h2 data-start="6515" data-end="6525">Summary</h2>
<p data-start="6527" data-end="6540"><code data-start="6527" data-end="6536">Codable</code> is:</p>
<ul data-start="6541" data-end="6705">
<li data-start="6541" data-end="6583">
<p data-start="6543" data-end="6583">One of the most important Swift features</p>
</li>
<li data-start="6584" data-end="6626">
<p data-start="6586" data-end="6626">Essential for networking and persistence</p>
</li>
<li data-start="6627" data-end="6663">
<p data-start="6629" data-end="6663">Frequently asked in iOS interviews</p>
</li>
<li data-start="6664" data-end="6705">
<p data-start="6666" data-end="6705">A strong indicator of Swift proficiency</p></li></ul>

# Real Interview Coding Exercises – Codable
### Exercise 1: Basic JSON Decoding
Problem
Decode the following JSON into a Swift model.
```
{
  "id": 10,
  "name": "Marwa",
  "email": "marwa@example.com"
}
```
Requirements
- Use Codable
- No custom decoding logic

#### Solution
```
struct User: Codable {
    let id: Int
    let name: String
    let email: String
}
```
#### Interview Focus
- Understanding of compiler synthesis
- Proper data types

### Exercise 2: Snake Case Conversion
Problem

Decode this JSON:
```
{
  "user_id": 7,
  "full_name": "Ahmed Ali"
}
```
#### Solution – Using CodingKeys
```
struct User: Codable {
    let userId: Int
    let fullName: String

    enum CodingKeys: String, CodingKey {
        case userId = "user_id"
        case fullName = "full_name"
    }
}
```
Alternative (Preferred in Real Projects)
```
decoder.keyDecodingStrategy = .convertFromSnakeCase
```
#### Interview Tip
👉 Mention trade-off between explicit mapping vs global strategy

### Exercise 3: Optional and Missing Keys
Problem
JSON may omit nickname.
```
{
  "id": 1,
  "name": "Omar"
}
```
#### Solution
```
struct User: Codable {
    let id: Int
    let name: String
    let nickname: String?
}
```
#### Interview Focus
- Missing keys → nil
- No decoding failure

### Exercise 4: Provide Default Values
Problem
If is_active is missing, default to false.
```
{
  "id": 5
}
```
#### Solution
```
struct User: Decodable {
    let id: Int
    let isActive: Bool

    enum CodingKeys: String, CodingKey {
        case id
        case isActive = "is_active"
    }

    init(from decoder: Decoder) throws {
        let container = try decoder.container(keyedBy: CodingKeys.self)
        id = try container.decode(Int.self, forKey: .id)
        isActive = (try? container.decode(Bool.self, forKey: .isActive)) ?? false
    }
}
```
#### Interview Focus
- Defensive decoding
- Avoid crashing on backend changes

### Exercise 5: Nested JSON
Problem
```
{
  "id": 1,
  "profile": {
    "age": 28,
    "country": "Egypt"
  }
}
```
### Solution
```
struct User: Codable {
    let id: Int
    let profile: Profile
}

struct Profile: Codable {
    let age: Int
    let country: String
}
```
### Exercise 6: Decode Array of Objects
Problem
```
[
  { "id": 1, "name": "A" },
  { "id": 2, "name": "B" }
]
```
#### Solution
```
let users = try decoder.decode([User].self, from: data)
```
#### Interview Focus
- Generic decoding
- Root-level arrays

### Exercise 7: Ignore Sensitive Fields
Problem
Do NOT encode password.
#### Solution
```
struct User: Encodable {
    let id: Int
    let username: String
    let password: String

    enum CodingKeys: String, CodingKey {
        case id, username
    }
}
```
#### Interview Focus
- Security awareness
- Custom encoding control

### Exercise 8: Decode Multiple Date Formats
Problem
Backend returns inconsistent date formats.
#### Solution
```
decoder.dateDecodingStrategy = .custom { decoder in
    let container = try decoder.singleValueContainer()
    let value = try container.decode(String.self)

    let formats = [
        "yyyy-MM-dd'T'HH:mm:ssZ",
        "yyyy-MM-dd"
    ]

    for format in formats {
        let formatter = DateFormatter()
        formatter.dateFormat = format
        if let date = formatter.date(from: value) {
            return date
        }
    }

    throw DecodingError.dataCorruptedError(
        in: container,
        debugDescription: "Invalid date format"
    )
}
```
#### Interview Focus
- Real-world backend inconsistency
- Custom decoding strategies

### Exercise 9: Polymorphic JSON (Advanced)
Problem
```
{
  "type": "video",
  "url": "example.com"
}
```
or
```
{
  "type": "image",
  "width": 300,
  "height": 200
}
```
#### Solution (Enum + Associated Values)
```
enum Media: Decodable {
    case video(Video)
    case image(Image)

    enum CodingKeys: String, CodingKey {
        case type
    }

    init(from decoder: Decoder) throws {
        let container = try decoder.container(keyedBy: CodingKeys.self)
        let type = try container.decode(String.self, forKey: .type)

        switch type {
        case "video":
            self = .video(try Video(from: decoder))
        case "image":
            self = .image(try Image(from: decoder))
        default:
            throw DecodingError.dataCorruptedError(
                forKey: .type,
                in: container,
                debugDescription: "Unknown type"
            )
        }
    }
}
```
#### Interview Focus
- Type discrimination
- Manual decoding control

### Exercise 10: DTO vs Domain Model (Clean Architecture)
Problem
Keep API models separate from business logic.
#### Solution
```
struct UserDTO: Codable {
    let id: Int
    let name: String
}

struct User {
    let id: Int
    let displayName: String
}

extension UserDTO {
    func toDomain() -> User {
        User(id: id, displayName: name.uppercased())
    }
}
```
#### Interview Focus
- Clean Architecture
- Separation of concerns

### Q: Why might Codable fail at runtime?
#### Answer:
- Type mismatch
- Unexpected null
- Missing non-optional key

### Q: When would you avoid Codable?
#### Answer:
- Extremely performance-critical paths
- Highly dynamic schemas

### Q: Codable vs Manual Parsing?
#### Answer:
- Codable preferred
- Manual only for edge cases