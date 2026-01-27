<h1 data-start="281" data-end="325">App ID vs App Store ID vs Bundle ID in iOS</h1>
<p data-start="327" data-end="562">When developing and distributing iOS apps, it’s crucial to understand the differences between <strong data-start="421" data-end="431">App ID</strong>, <strong data-start="433" data-end="446">Bundle ID</strong>, and <strong data-start="452" data-end="468">App Store ID</strong>. These identifiers serve different purposes in development, provisioning, and distribution.</p>
<hr data-start="564" data-end="567">
<h2 data-start="569" data-end="605">1️⃣ Bundle Identifier (Bundle ID)</h2>
<p data-start="607" data-end="856"><strong data-start="607" data-end="622">Definition:</strong><br data-start="622" data-end="625">
A <strong data-start="627" data-end="654">string defined in Xcode</strong> that uniquely identifies your app on a device and in the App Store. It is <strong data-start="729" data-end="813">user-facing in the sense that it identifies your app in settings and for updates</strong>, but it’s mostly a development identifier.</p>
<p data-start="858" data-end="873"><strong data-start="858" data-end="871">Location:</strong></p>
<ul data-start="874" data-end="964">
<li data-start="874" data-end="926">
<p data-start="876" data-end="926">Xcode → Target → General → <strong data-start="903" data-end="924">Bundle Identifier</strong></p>
</li>
<li data-start="927" data-end="964">
<p data-start="929" data-end="964"><code data-start="929" data-end="941">Info.plist</code> → <code data-start="944" data-end="964">CFBundleIdentifier</code></p>
</li>
</ul>
<p data-start="966" data-end="979"><strong data-start="966" data-end="977">Format:</strong></p>
<pre class="overflow-visible! px-0!" data-start="980" data-end="1011"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>com.companyname.appname
</span></span></code></div></div></pre>
<p data-start="1013" data-end="1035"><strong data-start="1013" data-end="1033">Purpose / Usage:</strong></p>
<ul data-start="1036" data-end="1184">
<li data-start="1036" data-end="1096">
<p data-start="1038" data-end="1096">Identify the app on devices for installation and updates</p>
</li>
<li data-start="1097" data-end="1143">
<p data-start="1099" data-end="1143">Required to match in provisioning profiles</p>
</li>
<li data-start="1144" data-end="1184">
<p data-start="1146" data-end="1184">Used at runtime for app-specific logic</p>
</li>
</ul>
<p data-start="1186" data-end="1200"><strong data-start="1186" data-end="1198">Example:</strong></p>
<pre class="overflow-visible! px-0!" data-start="1201" data-end="1233"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>com.mycompany.weatherapp
</span></span></code></div></div></pre>
<hr data-start="1235" data-end="1238">
<h2 data-start="1240" data-end="1278">2️⃣ App ID (Apple Developer Portal)</h2>
<p data-start="1280" data-end="1423"><strong data-start="1280" data-end="1295">Definition:</strong><br data-start="1295" data-end="1298">
An <strong data-start="1301" data-end="1331">Apple Developer identifier</strong> that links your app to Apple services. It combines your <strong data-start="1388" data-end="1399">Team ID</strong> with the <strong data-start="1409" data-end="1422">Bundle ID</strong>.</p>
<p data-start="1425" data-end="1438"><strong data-start="1425" data-end="1436">Format:</strong></p>
<pre class="overflow-visible! px-0!" data-start="1439" data-end="1468"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="language-xml"><span class="hljs-tag">&lt;<span class="hljs-name">TEAM_ID</span></span></span></span><span>&gt;.</span><span><span class="hljs-tag">&lt;<span class="hljs-name">BUNDLE_ID</span></span></span><span>&gt;
</span></span></code></div></div></pre>
<p data-start="1470" data-end="1485"><strong data-start="1470" data-end="1483">Location:</strong></p>
<ul data-start="1486" data-end="1616">
<li data-start="1486" data-end="1569">
<p data-start="1488" data-end="1569">Apple Developer Portal → Certificates, Identifiers &amp; Profiles → <strong data-start="1552" data-end="1567">Identifiers</strong></p>
</li>
<li data-start="1570" data-end="1616">
<p data-start="1572" data-end="1616">Xcode uses it implicitly during code signing</p>
</li>
</ul>
<p data-start="1618" data-end="1640"><strong data-start="1618" data-end="1638">Purpose / Usage:</strong></p>
<ul data-start="1641" data-end="1858">
<li data-start="1641" data-end="1735">
<p data-start="1643" data-end="1735">Enable app capabilities (Push Notifications, iCloud, App Groups, Sign In with Apple, etc.)</p>
</li>
<li data-start="1736" data-end="1787">
<p data-start="1738" data-end="1787">Used for provisioning profiles and code signing</p>
</li>
<li data-start="1788" data-end="1858">
<p data-start="1790" data-end="1858">Can be <strong data-start="1797" data-end="1809">explicit</strong> (specific app) or <strong data-start="1828" data-end="1840">wildcard</strong> (multiple apps)</p>
</li>
</ul>
<p data-start="1860" data-end="1874"><strong data-start="1860" data-end="1872">Example:</strong></p>
<pre class="overflow-visible! px-0!" data-start="1875" data-end="1918"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>ABCD123456.com.mycompany.weatherapp
</span></span></code></div></div></pre>
<p data-start="1920" data-end="1932"><strong data-start="1920" data-end="1930">Notes:</strong></p>
<ul data-start="1933" data-end="2081">
<li data-start="1933" data-end="1990">
<p data-start="1935" data-end="1990">Explicit App ID is required for advanced capabilities</p>
</li>
<li data-start="1991" data-end="2081">
<p data-start="1993" data-end="2081">Wildcard App ID (<code data-start="2010" data-end="2024">ABCD123456.*</code>) can be used for simple apps without advanced services</p>
</li>
</ul>
<hr data-start="2083" data-end="2086">
<h2 data-start="2088" data-end="2107">3️⃣ App Store ID</h2>
<p data-start="2109" data-end="2280"><strong data-start="2109" data-end="2124">Definition:</strong><br data-start="2124" data-end="2127">
A <strong data-start="2129" data-end="2151">numeric identifier</strong> generated by Apple when you create the app in <strong data-start="2198" data-end="2219">App Store Connect</strong>. It is used to reference the app in the App Store ecosystem.</p>
<p data-start="2282" data-end="2297"><strong data-start="2282" data-end="2295">Location:</strong></p>
<ul data-start="2298" data-end="2316">
<li data-start="2298" data-end="2316">
<p data-start="2300" data-end="2316">App Store URL:</p>
</li>
</ul>
<pre class="overflow-visible! px-0!" data-start="2317" data-end="2375"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-symbol">https:</span></span><span>/</span><span><span class="hljs-regexp">/apps.apple.com/us</span></span><span><span class="hljs-regexp">/app/day</span></span><span>-off/id1196145715
</span></span></code></div></div></pre>
<ul data-start="2376" data-end="2428">
<li data-start="2376" data-end="2428">
<p data-start="2378" data-end="2428">App Store Connect → App Information → <strong data-start="2416" data-end="2428">Apple ID</strong></p>
</li>
</ul>
<p data-start="2430" data-end="2443"><strong data-start="2430" data-end="2441">Format:</strong></p>
<pre class="overflow-visible! px-0!" data-start="2444" data-end="2464"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="language-xml"><span class="hljs-tag">&lt;<span class="hljs-name">Numeric</span></span></span></span><span> </span><span><span class="hljs-attr">ID</span></span><span>&gt;
</span></span></code></div></div></pre>
<p data-start="2466" data-end="2488"><strong data-start="2466" data-end="2486">Purpose / Usage:</strong></p>
<ul data-start="2489" data-end="2632">
<li data-start="2489" data-end="2543">
<p data-start="2491" data-end="2543">Unique identifier for the app in the <strong data-start="2528" data-end="2541">App Store</strong></p>
</li>
<li data-start="2544" data-end="2586">
<p data-start="2546" data-end="2586">Used in URLs, analytics, and API calls</p>
</li>
<li data-start="2587" data-end="2632">
<p data-start="2589" data-end="2632">Not related to code signing or provisioning</p>
</li>
</ul>
<p data-start="2634" data-end="2648"><strong data-start="2634" data-end="2646">Example:</strong></p>
<pre class="overflow-visible! px-0!" data-start="2649" data-end="2667"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>1196145715
</span></span></code></div></div></pre>
<hr data-start="2669" data-end="2672">
<h2 data-start="2674" data-end="2696">4️⃣ Key Differences</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Feature | Bundle ID | App ID | App Store ID
-- | -- | -- | --
Defined in | Xcode / Info.plist | Apple Developer Portal | App Store Connect
Format | Reverse-domain string | TeamID.BundleID | Numeric
Purpose | Identify app on device & runtime | Enable capabilities & code signing | Identify app in App Store & APIs
Audience | Developers & system | Developers & Apple | Users, analytics, Apple systems
Changeable | ⚠️ Limited (must match provisioning) | ⚠️ Limited | ❌ Cannot change

</div></div>
<hr data-start="3233" data-end="3236">
<h2 data-start="3238" data-end="3267">5️⃣ How They Work Together</h2>
<ol data-start="3269" data-end="3564">
<li data-start="3269" data-end="3343">
<p data-start="3272" data-end="3343"><strong data-start="3272" data-end="3285">Bundle ID</strong> → Defined in Xcode → Represents your app in the project</p>
</li>
<li data-start="3344" data-end="3465">
<p data-start="3347" data-end="3465"><strong data-start="3347" data-end="3357">App ID</strong> → Apple Developer Portal → Combines Team ID + Bundle ID → Enables capabilities, signing, and provisioning</p>
</li>
<li data-start="3466" data-end="3564">
<p data-start="3469" data-end="3564"><strong data-start="3469" data-end="3485">App Store ID</strong> → Assigned by Apple → Used externally in the App Store, analytics, and links</p>
</li>
</ol>
<p data-start="3566" data-end="3593"><strong data-start="3566" data-end="3591">Diagram (simplified):</strong></p>
<pre class="overflow-visible! px-0!" data-start="3594" data-end="3821"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attr">Bundle ID:</span></span><span> </span><span><span class="hljs-string">com.mycompany.weatherapp</span></span><span>
        </span><span><span class="hljs-string">│</span></span><span>
        </span><span><span class="hljs-string">▼</span></span><span>
</span><span><span class="hljs-attr">App ID:</span></span><span>  </span><span><span class="hljs-string">ABCD123456.com.mycompany.weatherapp</span></span><span>  </span><span><span class="hljs-string">(used</span></span><span> </span><span><span class="hljs-string">for</span></span><span> </span><span><span class="hljs-string">provisioning</span></span><span> </span><span><span class="hljs-string">&amp;</span></span><span> </span><span><span class="hljs-string">capabilities)</span></span><span>
        </span><span><span class="hljs-string">│</span></span><span>
        </span><span><span class="hljs-string">▼</span></span><span>
</span><span><span class="hljs-attr">App Store ID:</span></span><span> </span><span><span class="hljs-number">1196145715</span></span><span>  </span><span><span class="hljs-string">(used</span></span><span> </span><span><span class="hljs-string">for</span></span><span> </span><span><span class="hljs-string">App</span></span><span> </span><span><span class="hljs-string">Store</span></span><span> </span><span><span class="hljs-string">&amp;</span></span><span> </span><span><span class="hljs-string">analytics)</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="3823" data-end="3826">
<h3 data-start="3828" data-end="3841">✅ Summary</h3>
<ul data-start="3843" data-end="4071">
<li data-start="3843" data-end="3904">
<p data-start="3845" data-end="3904"><strong data-start="3845" data-end="3859">Bundle ID:</strong> Your app’s identifier in Xcode and devices</p>
</li>
<li data-start="3905" data-end="3998">
<p data-start="3907" data-end="3998"><strong data-start="3907" data-end="3918">App ID:</strong> Developer identifier combining Team ID + Bundle ID for signing &amp; capabilities</p>
</li>
<li data-start="3999" data-end="4071">
<p data-start="4001" data-end="4071"><strong data-start="4001" data-end="4018">App Store ID:</strong> Apple-generated numeric ID for App Store reference</p>
</li>
</ul>
<p data-start="4073" data-end="4278">Understanding these three identifiers is critical for <strong data-start="4127" data-end="4188">code signing, app capabilities, distribution, and updates</strong>. Misalignment between them can cause build, provisioning, or App Store submission issues.</p>
<hr data-start="4280" data-end="4283">
<p data-start="4285" data-end="4325"></p>