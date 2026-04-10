<h1 data-section-id="1p23y6n" data-start="121" data-end="159">📘 Module 6: Page Object Model (POM)</h1>
<hr data-start="161" data-end="164">
<h2 data-section-id="j1i9wh" data-start="166" data-end="204">📌 What is Page Object Model (POM)?</h2>
<ul data-start="206" data-end="473">
<li data-section-id="ov6vnc" data-start="206" data-end="280">
<strong data-start="208" data-end="235">Page Object Model (POM)</strong> is a <strong data-start="241" data-end="259">design pattern</strong> (❌ not a framework).
</li>
<li data-section-id="ssypjr" data-start="281" data-end="350">
Used to design <strong data-start="298" data-end="349">maintainable and scalable automation frameworks</strong>.
</li>
<li data-section-id="17egi9l" data-start="351" data-end="473">
Main idea:
<ul data-start="366" data-end="473">
<li data-section-id="1jgk46e" data-start="366" data-end="473">
Separate:
<ul data-start="382" data-end="473">
<li data-section-id="bjvxpl" data-start="382" data-end="423">
<strong data-start="384" data-end="421">Web Elements (Locators + Actions)</strong>
</li>
<li data-section-id="1cj9dvc" data-start="428" data-end="473">
<strong data-start="430" data-end="473">Test Logic (Test Methods + Validations)</strong>
</li>
</ul>
</li>
</ul>
</li>
</ul>
<hr data-start="475" data-end="478">
<h2 data-section-id="1hqcuxs" data-start="480" data-end="519">❗ Without POM (Traditional Approach)</h2>
<h3 data-section-id="h56q48" data-start="521" data-end="539">🧩 What we do:</h3>
<ul data-start="540" data-end="624">
<li data-section-id="2u8k16" data-start="540" data-end="624">
Everything in one class:
<ul data-start="569" data-end="624">
<li data-section-id="3ic7cj" data-start="569" data-end="579">
Locators
</li>
<li data-section-id="1fl0t0l" data-start="582" data-end="591">
Actions
</li>
<li data-section-id="h5oj0y" data-start="594" data-end="608">
Test methods
</li>
<li data-section-id="oa9df4" data-start="611" data-end="624">
Validations
</li>
</ul>
</li>
</ul>
<hr data-start="626" data-end="629">
<h3 data-section-id="fhrfip" data-start="631" data-end="646">⚠️ Problems</h3>
<h4 data-start="648" data-end="682">🔁 1. Duplication of Locators</h4>
<ul data-start="683" data-end="746">
<li data-section-id="12m2icp" data-start="683" data-end="746">
Same elements used in multiple tests → written multiple times
</li>
</ul>
<h4 data-start="748" data-end="776">🔧 2. Maintenance Issue</h4>
<ul data-start="777" data-end="822">
<li data-section-id="iua03d" data-start="777" data-end="822">
If locator changes → update in every test ❌
</li>
</ul>
<hr data-start="824" data-end="827">
<h2 data-section-id="dorgc0" data-start="829" data-end="842">✅ With POM</h2>
<h3 data-section-id="1swwmfm" data-start="844" data-end="861">💡 Core Idea:</h3>
<blockquote data-start="862" data-end="918">
<p data-start="864" data-end="918">Divide code into <strong data-start="881" data-end="897">Page Classes</strong> and <strong data-start="902" data-end="918">Test Classes</strong></p>
</blockquote>
<hr data-start="920" data-end="923">
<h2 data-section-id="1g7tdm5" data-start="925" data-end="944">🧱 POM Structure</h2>
<hr data-start="946" data-end="949">
<h3 data-section-id="izjqzs" data-start="951" data-end="978">📄 1. Page Object Class</h3>
<h4 data-start="980" data-end="994">Contains:</h4>
<ul data-start="995" data-end="1026">
<li data-section-id="13d1zp2" data-start="995" data-end="1007">
✅ Locators
</li>
<li data-section-id="8bfkf3" data-start="1008" data-end="1026">
✅ Action Methods
</li>
</ul>
<h4 data-start="1028" data-end="1050">Does NOT contain:</h4>
<ul data-start="1051" data-end="1096">
<li data-section-id="14hpxku" data-start="1051" data-end="1067">
❌ Test methods
</li>
<li data-section-id="v6j3vh" data-start="1068" data-end="1082">
❌ Assertions
</li>
<li data-section-id="rxj9ya" data-start="1083" data-end="1096">
❌ Test data
</li>
</ul>
<hr data-start="1098" data-end="1101">
<h3 data-section-id="1oyuopi" data-start="1103" data-end="1123">🧪 2. Test Class</h3>
<h4 data-start="1125" data-end="1139">Contains:</h4>
<ul data-start="1140" data-end="1171">
<li data-section-id="11l2lzr" data-start="1140" data-end="1156">
✅ Test methods
</li>
<li data-section-id="hls08k" data-start="1157" data-end="1171">
✅ Assertions
</li>
</ul>
<h4 data-start="1173" data-end="1195">Does NOT contain:</h4>
<ul data-start="1196" data-end="1236">
<li data-section-id="wq5fkv" data-start="1196" data-end="1208">
❌ Locators
</li>
<li data-section-id="1s7pfc" data-start="1209" data-end="1236">
❌ Direct element handling
</li>
</ul>
<hr data-start="1238" data-end="1241">
<h2 data-section-id="1c7c1iu" data-start="1243" data-end="1263">🧭 Execution Flow</h2>
<pre class="overflow-visible! px-0!" data-start="1265" data-end="1317"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="w-full overflow-x-hidden overflow-y-auto pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>Test Class → Page Object Class → Application</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1319" data-end="1322">
<h2 data-section-id="17ls7e1" data-start="1324" data-end="1345">🎯 Benefits of POM</h2>
<ul data-start="1347" data-end="1454">
<li data-section-id="1ygmnfi" data-start="1347" data-end="1362">
✅ Reusability
</li>
<li data-section-id="4ywfau" data-start="1363" data-end="1381">
✅ No duplication
</li>
<li data-section-id="1jjb1a" data-start="1382" data-end="1402">
✅ Easy maintenance
</li>
<li data-section-id="zw36al" data-start="1403" data-end="1422">
✅ Clean structure
</li>
<li data-section-id="174nnei" data-start="1423" data-end="1454">
✅ Scalable for large projects
</li>
</ul>
<hr data-start="1456" data-end="1459">
<h2 data-section-id="1okgjfz" data-start="1461" data-end="1494">🧩 Page Object Class Structure</h2>
<hr data-start="1496" data-end="1499">
<h3 data-section-id="fx7iob" data-start="1501" data-end="1522">🔧 1. Constructor</h3>
<pre class="overflow-visible! px-0!" data-start="1524" data-end="1593"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="w-full overflow-x-hidden overflow-y-auto"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span class="ͼe">LoginPage</span><span>(</span><span class="ͼe">WebDriver</span><span> driver) {</span><br><span>    </span><span class="ͼb">this</span><span class="ͼ8">.</span><span class="ͼe">driver</span><span> </span><span class="ͼ8">=</span><span> </span><span class="ͼe">driver</span><span>;</span><br><span>}</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="1595" data-end="1615">✔ Initializes driver</p>
<hr data-start="1617" data-end="1620">
<h3 data-section-id="1d7wyu3" data-start="1622" data-end="1663">📍 2. Locators (Without Page Factory)</h3>
<pre class="overflow-visible! px-0!" data-start="1665" data-end="1880"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="w-full overflow-x-hidden overflow-y-auto"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span class="ͼe">By</span><span> </span><span class="ͼe">txt_username_loc</span><span> </span><span class="ͼ8">=</span><span> </span><span class="ͼe">By</span><span class="ͼ8">.</span><span class="ͼe">xpath</span><span>(</span><span class="ͼc">"//input[@placeholder='Username']"</span><span>);</span><br><span class="ͼe">By</span><span> </span><span class="ͼe">txt_password_loc</span><span> </span><span class="ͼ8">=</span><span> </span><span class="ͼe">By</span><span class="ͼ8">.</span><span class="ͼe">xpath</span><span>(</span><span class="ͼc">"//input[@placeholder='Password']"</span><span>);</span><br><span class="ͼe">By</span><span> </span><span class="ͼe">btn_login_loc</span><span> </span><span class="ͼ8">=</span><span> </span><span class="ͼe">By</span><span class="ͼ8">.</span><span class="ͼe">xpath</span><span>(</span><span class="ͼc">"//button[normalize-space()='Login']"</span><span>);</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="1882" data-end="1885">
<h3 data-section-id="1r3vucf" data-start="1887" data-end="1911">⚙️ 3. Action Methods</h3>
<pre class="overflow-visible! px-0!" data-start="1913" data-end="2196"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="w-full overflow-x-hidden overflow-y-auto"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span class="ͼ8">public</span><span> </span><span class="ͼ8">void</span><span> </span><span class="ͼe">setUserName</span><span>(</span><span class="ͼe">String</span><span> </span><span class="ͼe">user</span><span>) {</span><br><span>    </span><span class="ͼe">driver</span><span class="ͼ8">.</span><span class="ͼe">findElement</span><span>(</span><span class="ͼe">txt_username_loc</span><span>)</span><span class="ͼ8">.</span><span class="ͼe">sendKeys</span><span>(</span><span class="ͼe">user</span><span>);</span><br><span>}</span><br><br><span class="ͼ8">public</span><span> </span><span class="ͼ8">void</span><span> </span><span class="ͼe">setPassword</span><span>(</span><span class="ͼe">String</span><span> </span><span class="ͼe">pwd</span><span>) {</span><br><span>    </span><span class="ͼe">driver</span><span class="ͼ8">.</span><span class="ͼe">findElement</span><span>(</span><span class="ͼe">txt_password_loc</span><span>)</span><span class="ͼ8">.</span><span class="ͼe">sendKeys</span><span>(</span><span class="ͼe">pwd</span><span>);</span><br><span>}</span><br><br><span class="ͼ8">public</span><span> </span><span class="ͼ8">void</span><span> </span><span class="ͼe">clickLogin</span><span>() {</span><br><span>    </span><span class="ͼe">driver</span><span class="ͼ8">.</span><span class="ͼe">findElement</span><span>(</span><span class="ͼe">btn_login_loc</span><span>)</span><span class="ͼ8">.</span><span class="ͼe">click</span><span>();</span><br><span>}</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2198" data-end="2201">
<h2 data-section-id="6yijzw" data-start="2203" data-end="2231">🧪 Test Class (Using POM)</h2>
<hr data-start="2233" data-end="2236">
<h3 data-section-id="1bc7vt1" data-start="2238" data-end="2250">🔹 Setup</h3>
<pre class="overflow-visible! px-0!" data-start="2252" data-end="2461"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="w-full overflow-x-hidden overflow-y-auto"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>@</span><span class="ͼe">BeforeClass</span><br><span class="ͼ8">void</span><span> </span><span class="ͼe">setup</span><span>() {</span><br><span>    </span><span class="ͼe">driver</span><span> </span><span class="ͼ8">=</span><span> </span><span class="ͼ8">new</span><span> </span><span class="ͼe">ChromeDriver</span><span>();</span><br><span>    </span><span class="ͼe">driver</span><span class="ͼ8">.</span><span class="ͼe">manage</span><span>()</span><span class="ͼ8">.</span><span class="ͼe">timeouts</span><span>()</span><span class="ͼ8">.</span><span class="ͼe">implicitlyWait</span><span>(</span><span class="ͼe">Duration</span><span class="ͼ8">.</span><span class="ͼe">ofSeconds</span><span>(</span><span class="ͼb">10</span><span>));</span><br><span>    </span><span class="ͼe">driver</span><span class="ͼ8">.</span><span class="ͼe">get</span><span>(</span><span class="ͼc">"URL"</span><span>);</span><br><span>    </span><span class="ͼe">driver</span><span class="ͼ8">.</span><span class="ͼe">manage</span><span>()</span><span class="ͼ8">.</span><span class="ͼe">window</span><span>()</span><span class="ͼ8">.</span><span class="ͼe">maximize</span><span>();</span><br><span>}</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2463" data-end="2466">
<h3 data-section-id="p3mthn" data-start="2468" data-end="2486">🔹 Test Method</h3>
<pre class="overflow-visible! px-0!" data-start="2488" data-end="2709"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="w-full overflow-x-hidden overflow-y-auto"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>@</span><span class="ͼe">Test</span><br><span class="ͼ8">void</span><span> </span><span class="ͼe">testLogin</span><span>() {</span><br><span>    </span><span class="ͼe">LoginPage</span><span> </span><span class="ͼe">lp</span><span> </span><span class="ͼ8">=</span><span> </span><span class="ͼ8">new</span><span> </span><span class="ͼe">LoginPage</span><span>(</span><span class="ͼe">driver</span><span>);</span><br><br><span>    </span><span class="ͼe">lp</span><span class="ͼ8">.</span><span class="ͼe">setUserName</span><span>(</span><span class="ͼc">"Admin"</span><span>);</span><br><span>    </span><span class="ͼe">lp</span><span class="ͼ8">.</span><span class="ͼe">setPassword</span><span>(</span><span class="ͼc">"admin123"</span><span>);</span><br><span>    </span><span class="ͼe">lp</span><span class="ͼ8">.</span><span class="ͼe">clickLogin</span><span>();</span><br><br><span>    </span><span class="ͼe">Assert</span><span class="ͼ8">.</span><span class="ͼe">assertEquals</span><span>(</span><span class="ͼe">driver</span><span class="ͼ8">.</span><span class="ͼe">getTitle</span><span>(), </span><span class="ͼc">"OrangeHRM"</span><span>);</span><br><span>}</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2711" data-end="2714">
<h3 data-section-id="dpzw4y" data-start="2716" data-end="2731">🔹 Teardown</h3>
<pre class="overflow-visible! px-0!" data-start="2733" data-end="2795"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="w-full overflow-x-hidden overflow-y-auto"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>@</span><span class="ͼe">AfterClass</span><br><span class="ͼ8">void</span><span> </span><span class="ͼe">tearDown</span><span>() {</span><br><span>    </span><span class="ͼe">driver</span><span class="ͼ8">.</span><span class="ͼe">quit</span><span>();</span><br><span>}</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2797" data-end="2800">
<h2 data-section-id="jcllem" data-start="2802" data-end="2819">🔑 Key Concept</h2>
<h3 data-section-id="1snpdx" data-start="2821" data-end="2846">Locator vs WebElement</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">

<table>
<tr>
<th>Type</th>
<th>Meaning</th>
</tr>
<tr>
<td>By</td>
<td>Locator only</td>
</tr>
<tr>
<td>WebElement</td>
<td>Actual element</td>
</tr>
</table>

</div></div>
<h2 data-section-id="dq818x" data-start="2949" data-end="2982">⚡ SelectorHub (Important Tool)</h2>
<hr data-start="2984" data-end="2987">
<h3 data-section-id="13nolfw" data-start="2989" data-end="3008">🔹 Free Version</h3>
<ul data-start="3009" data-end="3045">
<li data-section-id="70dr6n" data-start="3009" data-end="3045">
Need to click inspector repeatedly
</li>
</ul>
<hr data-start="3047" data-end="3050">
<h3 data-section-id="1sdrys5" data-start="3052" data-end="3070">🔹 Pro Version</h3>
<ul data-start="3072" data-end="3137">
<li data-section-id="1hc24va" data-start="3072" data-end="3111">
Click once → select multiple elements
</li>
<li data-section-id="qs65qc" data-start="3112" data-end="3137">
Auto generates locators
</li>
</ul>
<hr data-start="3139" data-end="3142">
<h3 data-section-id="1nv3ylt" data-start="3144" data-end="3159">🎯 Benefits</h3>
<ul data-start="3161" data-end="3223">
<li data-section-id="1eq3pma" data-start="3161" data-end="3176">
🚀 Saves time
</li>
<li data-section-id="2nems4" data-start="3177" data-end="3199">
❌ Reduces repetition
</li>
<li data-section-id="1f11hk5" data-start="3200" data-end="3223">
⚡ Faster POM creation
</li>
</ul>
<hr data-start="3225" data-end="3228">
<h3 data-section-id="1ho5y7y" data-start="3230" data-end="3250">🔄 Reset Feature</h3>
<ul data-start="3251" data-end="3292">
<li data-section-id="12b20n9" data-start="3251" data-end="3292">
Reset to default locator format anytime
</li>
</ul>
<hr data-start="3294" data-end="3297">
<h2 data-section-id="14gcd4j" data-start="3299" data-end="3337">🔥 Page Factory (Advanced Approach)</h2>
<hr data-start="3339" data-end="3342">
<h2 data-section-id="1rlw21o" data-start="3344" data-end="3371">📌 What is Page Factory?</h2>
<ul data-start="3373" data-end="3453">
<li data-section-id="1kxx3pm" data-start="3373" data-end="3398">
Selenium built-in class
</li>
<li data-section-id="1sido8z" data-start="3399" data-end="3453">
Uses:
<ul data-start="3409" data-end="3453">
<li data-section-id="1b7tt12" data-start="3409" data-end="3420">
<code data-start="3411" data-end="3420">@FindBy</code>
</li>
<li data-section-id="v8szfb" data-start="3423" data-end="3453">
<code data-start="3425" data-end="3453">PageFactory.initElements()</code>
</li>
</ul>
</li>
</ul>
<hr data-start="3455" data-end="3458">
<h2 data-section-id="y2fkwo" data-start="3460" data-end="3488">🧱 Page Factory Structure</h2>
<hr data-start="3490" data-end="3493">
<h3 data-section-id="hjupf" data-start="3495" data-end="3525">🔧 Constructor (Important)</h3>
<pre class="overflow-visible! px-0!" data-start="3527" data-end="3654"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="w-full overflow-x-hidden overflow-y-auto"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span class="ͼe">LoginPage2</span><span>(</span><span class="ͼe">WebDriver</span><span> driver) {</span><br><span>    </span><span class="ͼb">this</span><span class="ͼ8">.</span><span class="ͼe">driver</span><span> </span><span class="ͼ8">=</span><span> </span><span class="ͼe">driver</span><span>;</span><br><span>    </span><span class="ͼe">PageFactory</span><span class="ͼ8">.</span><span class="ͼe">initElements</span><span>(</span><span class="ͼe">driver</span><span>, </span><span class="ͼb">this</span><span>); </span><span class="ͼ6">// Mandatory</span><br><span>}</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="3656" data-end="3659">
<h3 data-section-id="1ss8c39" data-start="3661" data-end="3690">📍 Locators using @FindBy</h3>
<pre class="overflow-visible! px-0!" data-start="3692" data-end="3930"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="w-full overflow-x-hidden overflow-y-auto"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>@</span><span class="ͼe">FindBy</span><span>(</span><span class="ͼe">xpath</span><span class="ͼ8">=</span><span class="ͼc">"//input[@placeholder='Username']"</span><span>)</span><br><span class="ͼe">WebElement</span><span> </span><span class="ͼe">txt_username</span><span>;</span><br><br><span>@</span><span class="ͼe">FindBy</span><span>(</span><span class="ͼe">xpath</span><span class="ͼ8">=</span><span class="ͼc">"//input[@placeholder='Password']"</span><span>)</span><br><span class="ͼe">WebElement</span><span> </span><span class="ͼe">txt_password</span><span>;</span><br><br><span>@</span><span class="ͼe">FindBy</span><span>(</span><span class="ͼe">xpath</span><span class="ͼ8">=</span><span class="ͼc">"//button[normalize-space()='Login']"</span><span>)</span><br><span class="ͼe">WebElement</span><span> </span><span class="ͼe">btn_login</span><span>;</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="3932" data-end="3935">
<h2 data-section-id="1mbi8qv" data-start="3937" data-end="3972">⚙️ Action Methods (Page Factory)</h2>
<pre class="overflow-visible! px-0!" data-start="3974" data-end="4185"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="w-full overflow-x-hidden overflow-y-auto"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span class="ͼ8">public</span><span> </span><span class="ͼ8">void</span><span> </span><span class="ͼe">setUserName</span><span>(</span><span class="ͼe">String</span><span> </span><span class="ͼe">user</span><span>) {</span><br><span>    </span><span class="ͼe">txt_username</span><span class="ͼ8">.</span><span class="ͼe">sendKeys</span><span>(</span><span class="ͼe">user</span><span>);</span><br><span>}</span><br><br><span class="ͼ8">public</span><span> </span><span class="ͼ8">void</span><span> </span><span class="ͼe">setPassword</span><span>(</span><span class="ͼe">String</span><span> </span><span class="ͼe">pwd</span><span>) {</span><br><span>    </span><span class="ͼe">txt_password</span><span class="ͼ8">.</span><span class="ͼe">sendKeys</span><span>(</span><span class="ͼe">pwd</span><span>);</span><br><span>}</span><br><br><span class="ͼ8">public</span><span> </span><span class="ͼ8">void</span><span> </span><span class="ͼe">clickLogin</span><span>() {</span><br><span>    </span><span class="ͼe">btn_login</span><span class="ͼ8">.</span><span class="ͼe">click</span><span>();</span><br><span>}</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="4187" data-end="4190">
<h2 data-section-id="1vhca3w" data-start="4192" data-end="4224">📦 Handling Multiple Elements</h2>
<pre class="overflow-visible! px-0!" data-start="4226" data-end="4282"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="w-full overflow-x-hidden overflow-y-auto"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>@</span><span class="ͼe">FindBy</span><span>(</span><span class="ͼe">tagName</span><span class="ͼ8">=</span><span class="ͼc">"a"</span><span>)</span><br><span class="ͼe">List</span><span>&lt;</span><span class="ͼe">WebElement</span><span>&gt; </span><span class="ͼe">links</span><span>;</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="4284" data-end="4295">✔ Used for:</p>
<ul data-start="4296" data-end="4320">
<li data-section-id="16rabej" data-start="4296" data-end="4303">
Links
</li>
<li data-section-id="16raz4p" data-start="4304" data-end="4311">
Lists
</li>
<li data-section-id="5s09k5" data-start="4312" data-end="4320">
Tables
</li>
</ul>
<hr data-start="4322" data-end="4325">
<h2 data-section-id="15hngx0" data-start="4327" data-end="4359">🔄 Alternative @FindBy Syntax</h2>
<hr data-start="4361" data-end="4364">
<h3 data-section-id="14b0rfr" data-start="4366" data-end="4382">🔹 Preferred</h3>
<pre class="overflow-visible! px-0!" data-start="4384" data-end="4416"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="w-full overflow-x-hidden overflow-y-auto"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>@</span><span class="ͼe">FindBy</span><span>(</span><span class="ͼe">xpath</span><span class="ͼ8">=</span><span class="ͼc">"..."</span><span>)</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="4418" data-end="4421">
<h3 data-section-id="18c0mel" data-start="4423" data-end="4441">🔹 Alternative</h3>
<pre class="overflow-visible! px-0!" data-start="4443" data-end="4494"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="w-full overflow-x-hidden overflow-y-auto"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>@</span><span class="ͼe">FindBy</span><span>(</span><span class="ͼe">how</span><span> </span><span class="ͼ8">=</span><span> </span><span class="ͼe">How</span><span class="ͼ8">.</span><span class="ͼe">XPATH</span><span>, </span><span class="ͼe">using</span><span> </span><span class="ͼ8">=</span><span> </span><span class="ͼc">"..."</span><span>)</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="4496" data-end="4499">
<h2 data-section-id="1m42do0" data-start="4501" data-end="4535">⚖️ Without vs With Page Factory</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">

<table>
<tr>
<th>Locator Type</th>
<th>By</th>
<th>WebElement</th>
</tr>
<tr>
<td>findElement()</td>
<td>Required</td>
<td>Not Required</td>
</tr>
<tr>
<td>Code Length</td>
<td>More</td>
<td>Less</td>
</tr>
<tr>
<td>Readability</td>
<td>Medium</td>
<td>High</td>
</tr>
</table>

</div></div>

<h2 data-section-id="1pp45wu" data-start="4755" data-end="4781">📂 TestNG XML Execution</h2>
<hr data-start="4783" data-end="4786">
<h3 data-section-id="8b7aga" data-start="4788" data-end="4802">🔹 Example</h3>
<pre class="overflow-visible! px-0!" data-start="4804" data-end="4942"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="w-full overflow-x-hidden overflow-y-auto"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span class="ͼg">&lt;suite</span><span> </span><span class="ͼf">name</span><span class="ͼ8">=</span><span class="ͼc">"Suite"</span><span class="ͼg">&gt;</span><br><span>  </span><span class="ͼg">&lt;test</span><span> </span><span class="ͼf">name</span><span class="ͼ8">=</span><span class="ͼc">"Test"</span><span class="ͼg">&gt;</span><br><span>    </span><span class="ͼg">&lt;classes&gt;</span><br><span>      </span><span class="ͼg">&lt;class</span><span> </span><span class="ͼf">name</span><span class="ͼ8">=</span><span class="ͼc">"day47.LoginTest"</span><span class="ͼg">/&gt;</span><br><span>    </span><span class="ͼg">&lt;/classes&gt;</span><br><span>  </span><span class="ͼg">&lt;/test&gt;</span><br><span class="ͼg">&lt;/suite&gt;</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="4944" data-end="4947">
<h3 data-section-id="4okofl" data-start="4949" data-end="4965">📌 Important</h3>
<ul data-start="4966" data-end="5019">
<li data-section-id="6o73fq" data-start="4966" data-end="4995">
Only Test Class is included
</li>
<li data-section-id="vcuyb9" data-start="4996" data-end="5019">
NOT Page Object class
</li>
</ul>
<hr data-start="5021" data-end="5024">
<h2 data-section-id="pmgqjg" data-start="5026" data-end="5045">🔄 Full Workflow</h2>
<pre class="overflow-visible! px-0!" data-start="5047" data-end="5099"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="w-full overflow-x-hidden overflow-y-auto pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>XML → Test Class → Page Object → Application</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="5101" data-end="5104">
<h2 data-section-id="9y3zm" data-start="5106" data-end="5150">⚠️ Alternative Approach (Not Recommended)</h2>
<ul data-start="5152" data-end="5190">
<li data-section-id="5t7pya" data-start="5152" data-end="5190">
Store locators in <code data-start="5172" data-end="5185">.properties</code> file
</li>
</ul>
<p data-start="5192" data-end="5201">❌ Issues:</p>
<ul data-start="5202" data-end="5228">
<li data-section-id="1krvw6l" data-start="5202" data-end="5218">
Hard to manage
</li>
<li data-section-id="5vu4q0" data-start="5219" data-end="5228">
Complex
</li>
</ul>
<hr data-start="5230" data-end="5233">
<h2 data-section-id="1fhpm2y" data-start="5235" data-end="5254">🧠 Key Takeaways</h2>
<ul data-start="5256" data-end="5470">
<li data-section-id="p4v6i5" data-start="5256" data-end="5286">
POM = Separation of concerns
</li>
<li data-section-id="tx7i38" data-start="5287" data-end="5363">
Two approaches:
<ul data-start="5307" data-end="5363">
<li data-section-id="kyu8xv" data-start="5307" data-end="5329">
Without Page Factory
</li>
<li data-section-id="1jyh8tl" data-start="5332" data-end="5363">
With Page Factory (Preferred)
</li>
</ul>
</li>
<li data-section-id="1gzxijr" data-start="5364" data-end="5407">
Page Factory reduces:
<ul data-start="5390" data-end="5407">
<li data-section-id="1j41679" data-start="5390" data-end="5396">
Code
</li>
<li data-section-id="1yrnftw" data-start="5399" data-end="5407">
Effort
</li>
</ul>
</li>
<li data-section-id="1523zfu" data-start="5408" data-end="5442">
70% effort → Page Object classes
</li>
<li data-section-id="j2w1we" data-start="5443" data-end="5470">
30% effort → Test classes
</li>
</ul>
<hr data-start="5472" data-end="5475">
<h2 data-section-id="rybbxl" data-start="5477" data-end="5502">🔥 Interview Questions</h2>
<hr data-start="5504" data-end="5507">
<h3 data-section-id="qv0y6g" data-start="5509" data-end="5527">❓ What is POM?</h3>
<ul data-start="5528" data-end="5583">
<li data-section-id="1reoywe" data-start="5528" data-end="5583">
Design pattern to separate UI elements and test logic
</li>
</ul>
<hr data-start="5585" data-end="5588">
<h3 data-section-id="rat4sd" data-start="5590" data-end="5617">❓ What is Page Factory?</h3>
<ul data-start="5618" data-end="5669">
<li data-section-id="15554k2" data-start="5618" data-end="5669">
Selenium class to implement POM using annotations
</li>
</ul>
<hr data-start="5671" data-end="5674">
<h3 data-section-id="14j4uq9" data-start="5676" data-end="5698">❓ Why use @FindBy?</h3>
<ul data-start="5699" data-end="5728">
<li data-section-id="1bw559e" data-start="5699" data-end="5728">
Avoid <code data-start="5707" data-end="5722">findElement()</code> usage
</li>
</ul>
<hr data-start="5730" data-end="5733">
<h3 data-section-id="2f8fee" data-start="5735" data-end="5785"><span role="text">❓ What happens if <code data-start="5757" data-end="5773">initElements()</code> is missing?</span></h3>
<ul data-start="5786" data-end="5815">
<li data-section-id="idix4q" data-start="5786" data-end="5815">
Elements won’t initialize ❌
</li>
</ul>
<hr data-start="5817" data-end="5820">
<h3 data-section-id="1wwlc6v" data-start="5822" data-end="5857">❓ Difference: By vs WebElement?</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
By | WebElement
-- | --
Locator | Actual element

</div></div>

<hr data-start="5929" data-end="5932">
<h2 data-section-id="6avq48" data-start="5934" data-end="5953">🚀 Final Summary</h2>
<ul data-start="5955" data-end="6079">
<li data-section-id="1tg4xc0" data-start="5955" data-end="5985">
Always use POM in frameworks
</li>
<li data-section-id="11nojm7" data-start="5986" data-end="6016">
Prefer Page Factory approach
</li>
<li data-section-id="iny14d" data-start="6017" data-end="6049">
Use SelectorHub for efficiency
</li>
<li data-section-id="2jkoa9" data-start="6050" data-end="6079">
Focus on Page Object design</li></ul>