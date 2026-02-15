<h1 data-start="188" data-end="241">Struct <code data-start="197" data-end="203">init</code> vs Class <code data-start="213" data-end="219">init</code> vs <code data-start="223" data-end="241">convenience init</code></h1>
<hr data-start="243" data-end="246">
<h2 data-start="248" data-end="275">1️⃣ <code data-start="255" data-end="263">struct</code> Initializer</h2>
<h3 data-start="277" data-end="290">Key Rules</h3>
<ul data-start="291" data-end="450">
<li data-start="291" data-end="335">
<p data-start="293" data-end="335">Gets a <strong data-start="300" data-end="335">memberwise initializer for free</strong></p>
</li>
<li data-start="336" data-end="352">
<p data-start="338" data-end="352">No inheritance</p>
</li>
<li data-start="353" data-end="376">
<p data-start="355" data-end="376">No <code data-start="358" data-end="376">convenience init</code></p>
</li>
<li data-start="377" data-end="420">
<p data-start="379" data-end="420">Must initialize <strong data-start="395" data-end="420">all stored properties</strong></p>
</li>
<li data-start="421" data-end="450">
<p data-start="423" data-end="450">Value type (copy semantics)</p>
</li>
</ul>
<h3 data-start="452" data-end="463">Example</h3>

```
struct Person {
   var name: String
   var age: Int
}

// Auto-generated:
Person(name: "Ahmed", age: 30)
```
<h3 data-start="586" data-end="601">Custom Init</h3>
<pre class="overflow-visible! px-0!" data-start="603" data-end="749"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-swift">struct Person {
    var name: String
    var age: Int

    init(name: String) {
        self.name = name
        self.age =0
    }
}
</span></span></code></div></div></pre>
<p data-start="751" data-end="850">⚠️ Defining a custom <code data-start="772" data-end="778">init</code> <strong data-start="779" data-end="790">removes</strong> the memberwise initializer (unless you keep it explicitly).</p>
<hr data-start="852" data-end="855">
<h3 data-start="857" data-end="884">When to Use Struct Init</h3>
<ul data-start="885" data-end="957">
<li data-start="885" data-end="898">
<p data-start="887" data-end="898">Data models</p>
</li>
<li data-start="899" data-end="905">
<p data-start="901" data-end="905">DTOs</p>
</li>
<li data-start="906" data-end="932">
<p data-start="908" data-end="932">Value semantics required</p>
</li>
<li data-start="933" data-end="957">
<p data-start="935" data-end="957">Thread-safe by default</p>
</li>
</ul>
<hr data-start="959" data-end="962">
<h2 data-start="964" data-end="1008">2️⃣ Class Designated Initializer (<code data-start="1001" data-end="1007">init</code>)</h2>
<h3 data-start="1010" data-end="1023">Key Rules</h3>
<ul data-start="1024" data-end="1148">
<li data-start="1024" data-end="1058">
<p data-start="1026" data-end="1058">❌ No auto memberwise initializer</p>
</li>
<li data-start="1059" data-end="1081">
<p data-start="1061" data-end="1081">Supports inheritance</p>
</li>
<li data-start="1082" data-end="1117">
<p data-start="1084" data-end="1117">Uses <strong data-start="1089" data-end="1117">two-phase initialization</strong></p>
</li>
<li data-start="1118" data-end="1148">
<p data-start="1120" data-end="1148">Reference type (ARC-managed)</p>
</li>
</ul>
<h3 data-start="1150" data-end="1161">Example</h3>

```
class Person {
    var name: String
    var age: Int

   init(name: String, age: Int) {
        self.name = name
        self.age = age
    }
}
```
<hr data-start="1322" data-end="1325">
<h3 data-start="1327" data-end="1379">Two-Phase Initialization (Interview Favorite 🔥)</h3>
<p data-start="1381" data-end="1392"><strong data-start="1381" data-end="1392">Phase 1</strong></p>
<ul data-start="1393" data-end="1440">
<li data-start="1393" data-end="1440">
<p data-start="1395" data-end="1440">Initialize all stored properties of the class</p>
</li>
</ul>
<p data-start="1442" data-end="1453"><strong data-start="1442" data-end="1453">Phase 2</strong></p>
<ul data-start="1454" data-end="1525">
<li data-start="1454" data-end="1487">
<p data-start="1456" data-end="1487"><code data-start="1456" data-end="1462">self</code> is now fully initialized</p>
</li>
<li data-start="1488" data-end="1525">
<p data-start="1490" data-end="1525">Safe to access methods / properties</p>
</li>
</ul>
<hr data-start="1527" data-end="1530">
<h3 data-start="1532" data-end="1558">When to Use Class Init</h3>
<ul data-start="1559" data-end="1646">
<li data-start="1559" data-end="1577">
<p data-start="1561" data-end="1577">Identity matters</p>
</li>
<li data-start="1578" data-end="1600">
<p data-start="1580" data-end="1600">Shared mutable state</p>
</li>
<li data-start="1601" data-end="1623">
<p data-start="1603" data-end="1623">Inheritance required</p>
</li>
<li data-start="1624" data-end="1646">
<p data-start="1626" data-end="1646">ARC lifecycle needed</p>
</li>
</ul>
<hr data-start="1648" data-end="1651">
<h2 data-start="1653" data-end="1693">3️⃣ <code data-start="1660" data-end="1678">convenience init</code> (Classes Only)</h2>
<h3 data-start="1695" data-end="1706">Purpose</h3>
<ul data-start="1707" data-end="1829">
<li data-start="1707" data-end="1739">
<p data-start="1709" data-end="1739">Secondary / helper initializer</p>
</li>
<li data-start="1740" data-end="1793">
<p data-start="1742" data-end="1793">Must call another initializer in the <strong data-start="1779" data-end="1793">same class</strong></p>
</li>
<li data-start="1794" data-end="1829">
<p data-start="1796" data-end="1829">Cannot call <code data-start="1808" data-end="1820">super.init</code> directly</p>
</li>
</ul>
<h3 data-start="1831" data-end="1842">Example</h3>

```
class Person{
    var name: String
    var age: Int

    init(name: String, age: Int) {
       self.name = name
       self.age = age
    }

   convenience init(name: String) {
       self.init(name: name, age: 0)
    }
}
```
<hr data-start="2085" data-end="2088">
<h3 data-start="2090" data-end="2130">Rules (Must Memorize for Interviews)</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
<img width="620" height="221" alt="Screenshot 2026-02-15 at 2 26 30 AM" src="https://github.com/user-attachments/assets/316920b2-bb4a-4e68-94c3-9634089c0ac9" />

### Designated vs Convenience (Class Only)
```
Designated init
   ↑
Convenience init
```
- Designated initializers do the real work
- Convenience initializers are shortcuts

### Struct vs Class vs Convenience Init (Comparison Table)
<img width="782" height="319" alt="Screenshot 2026-02-15 at 2 27 26 AM" src="https://github.com/user-attachments/assets/c02d8c9c-ed66-48c2-90bb-d0a1057057ba" />

</div></div>
<hr data-start="2876" data-end="2879">
<h2 data-start="2881" data-end="2913">Common Interview Questions 🔥</h2>
<h3 data-start="2915" data-end="2959">Q: Why no <code data-start="2929" data-end="2947">convenience init</code> in structs?</h3>
<p data-start="2960" data-end="3041"><strong data-start="2960" data-end="2971">Answer:</strong><br data-start="2971" data-end="2974">
Structs don’t support inheritance or initializer delegation chains.</p>
<hr data-start="3043" data-end="3046">
<h3 data-start="3048" data-end="3101">Q: Why must <code data-start="3064" data-end="3082">convenience init</code> call another init?</h3>
<p data-start="3102" data-end="3190"><strong data-start="3102" data-end="3113">Answer:</strong><br data-start="3113" data-end="3116">
To guarantee full initialization before use and maintain two-phase safety.</p>
<hr data-start="3192" data-end="3195">
<h3 data-start="3197" data-end="3247">Q: Can a subclass override a convenience init?</h3>
<p data-start="3248" data-end="3316"><strong data-start="3248" data-end="3259">Answer:</strong><br data-start="3259" data-end="3262">
❌ No — only designated initializers can be overridden.</p>
<hr data-start="3318" data-end="3321">
<h3 data-start="3323" data-end="3370">Q: Can a struct have multiple initializers?</h3>
<p data-start="3371" data-end="3447"><strong data-start="3371" data-end="3382">Answer:</strong><br data-start="3382" data-end="3385">
✅ Yes, but custom inits remove the synthesized memberwise one.</p>
<hr data-start="3449" data-end="3452">
<h2 data-start="3454" data-end="3493">Interview One-Liner (Gold Answer 🥇)</h2>
<blockquote data-start="3495" data-end="3701">
<p data-start="3497" data-end="3701">“Struct initializers are simple and value-based, class initializers enforce two-phase initialization, and convenience initializers exist only to provide safer shortcuts on top of designated initializers.”</p>
</blockquote>
<hr data-start="3703" data-end="3706">
<p data-start="3708" data-end="3725"></p>