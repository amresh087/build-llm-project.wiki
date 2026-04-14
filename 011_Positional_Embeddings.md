
<img width="700" height="311" alt="Screenshot 2026-02-14 at 11 21 09 AM" src="https://github.com/user-attachments/assets/670ba90e-b25f-42c3-a8ec-9b7f62607018" />

<img width="700" height="222" alt="Screenshot 2026-02-14 at 11 23 03 AM" src="https://github.com/user-attachments/assets/462206c0-7001-4c1f-b747-e89fca169c6c" />


<img width="656" height="242" alt="Screenshot 2026-02-14 at 11 45 44 AM" src="https://github.com/user-attachments/assets/d543b530-30ba-493e-af66-6d19b2185574" />


<h2 data-start="582" data-end="611"><strong data-start="585" data-end="611">🎯 Learning Objectives</strong></h2>
<p data-start="613" data-end="664">After completing this lecture, you will be able to:</p>
<ul data-start="666" data-end="955">
<li data-start="666" data-end="728">
<p data-start="668" data-end="728"><strong data-start="668" data-end="682">Understand</strong> why token embeddings alone are insufficient</p>
</li>
<li data-start="729" data-end="787">
<p data-start="731" data-end="787"><strong data-start="731" data-end="742">Explain</strong> absolute vs relative positional embeddings</p>
</li>
<li data-start="788" data-end="835">
<p data-start="790" data-end="835"><strong data-start="790" data-end="803">Implement</strong> learned positional embeddings</p>
</li>
<li data-start="836" data-end="893">
<p data-start="838" data-end="893"><strong data-start="838" data-end="852">Understand</strong> embedding dimensions and tensor shapes</p>
</li>
<li data-start="894" data-end="955">
<p data-start="896" data-end="955"><strong data-start="896" data-end="907">Prepare</strong> final input embeddings for Transformer models</p>
</li>
</ul>
<hr data-start="957" data-end="960">
<h2 data-start="962" data-end="995"><strong data-start="965" data-end="995">🧠 Recap: Token Embeddings</strong></h2>
<h3 data-start="997" data-end="1020"><strong data-start="1001" data-end="1020">1. Tokenization</strong></h3>
<ul data-start="1021" data-end="1152">
<li data-start="1021" data-end="1058">
<p data-start="1023" data-end="1058">Input text is split into <strong data-start="1048" data-end="1058">tokens</strong></p>
</li>
<li data-start="1059" data-end="1098">
<p data-start="1061" data-end="1098">A <strong data-start="1063" data-end="1098">token is not always a full word</strong></p>
</li>
<li data-start="1099" data-end="1152">
<p data-start="1101" data-end="1152">Subword tokenization is commonly used in GPT models</p>
</li>
</ul>
<hr data-start="1154" data-end="1157">
<h3 data-start="1159" data-end="1192"><strong data-start="1163" data-end="1192">2. Vocabulary &amp; Token IDs</strong></h3>
<ul data-start="1193" data-end="1326">
<li data-start="1193" data-end="1232">
<p data-start="1195" data-end="1232">Tokens are stored in a <strong data-start="1218" data-end="1232">vocabulary</strong></p>
</li>
<li data-start="1233" data-end="1275">
<p data-start="1235" data-end="1275">Each token maps to a unique <strong data-start="1263" data-end="1275">token ID</strong></p>
</li>
<li data-start="1276" data-end="1326">
<p data-start="1278" data-end="1326">GPT models have approximately <strong data-start="1308" data-end="1326">50,000+ tokens</strong></p>
</li>
</ul>
<hr data-start="1328" data-end="1331">
<h3 data-start="1333" data-end="1360"><strong data-start="1337" data-end="1360">3. Token Embeddings</strong></h3>
<ul data-start="1361" data-end="1491">
<li data-start="1361" data-end="1404">
<p data-start="1363" data-end="1404">Token IDs are mapped to <strong data-start="1387" data-end="1404">dense vectors</strong></p>
</li>
<li data-start="1405" data-end="1491">
<p data-start="1407" data-end="1415">Purpose:</p>
<ul data-start="1418" data-end="1491">
<li data-start="1418" data-end="1448">
<p data-start="1420" data-end="1448">Capture <strong data-start="1428" data-end="1448">semantic meaning</strong></p>
</li>
<li data-start="1451" data-end="1491">
<p data-start="1453" data-end="1491">Preserve relationships between words</p>
</li>
</ul>
</li>
</ul>
<p data-start="1493" data-end="1506"><strong data-start="1493" data-end="1506">Examples:</strong></p>
<ul data-start="1507" data-end="1543">
<li data-start="1507" data-end="1524">
<p data-start="1509" data-end="1524"><strong data-start="1509" data-end="1524">dog ↔ puppy</strong></p>
</li>
<li data-start="1525" data-end="1543">
<p data-start="1527" data-end="1543"><strong data-start="1527" data-end="1543">cat ↔ kitten</strong></p>
</li>
</ul>
<hr data-start="1545" data-end="1548">
<h2 data-start="1550" data-end="1599"><strong data-start="1553" data-end="1599">❗ The Core Problem: Token Order Is Missing</strong></h2>
<p data-start="1601" data-end="1645">Token embeddings <strong data-start="1618" data-end="1644">do not encode position</strong>.</p>
<p data-start="1647" data-end="1669"><strong data-start="1647" data-end="1669">Example sentences:</strong></p>
<ul data-start="1670" data-end="1723">
<li data-start="1670" data-end="1696">
<p data-start="1672" data-end="1696"><code data-start="1672" data-end="1696">the cat sat on the mat</code></p>
</li>
<li data-start="1697" data-end="1723">
<p data-start="1699" data-end="1723"><code data-start="1699" data-end="1723">on the mat the cat sat</code></p>
</li>
</ul>
<p data-start="1725" data-end="1737"><strong data-start="1725" data-end="1737">Problem:</strong></p>
<ul data-start="1738" data-end="1801">
<li data-start="1738" data-end="1759">
<p data-start="1740" data-end="1759">Tokens are the same</p>
</li>
<li data-start="1760" data-end="1780">
<p data-start="1762" data-end="1780">Order is different</p>
</li>
<li data-start="1781" data-end="1801">
<p data-start="1783" data-end="1801">Meaning can change</p>
</li>
</ul>
<p data-start="1803" data-end="1882">➡️ Without positional encoding, Transformers treat text like a <strong data-start="1866" data-end="1882">bag of words</strong></p>
<hr data-start="1884" data-end="1887">
<h2 data-start="1889" data-end="1934"><strong data-start="1892" data-end="1934">🧩 Why Positional Encoding Is Required</strong></h2>
<p data-start="1936" data-end="1949">Transformers:</p>
<ul data-start="1950" data-end="2030">
<li data-start="1950" data-end="1982">
<p data-start="1952" data-end="1982">Process tokens <strong data-start="1967" data-end="1982">in parallel</strong></p>
</li>
<li data-start="1983" data-end="2030">
<p data-start="1985" data-end="2030">Have <strong data-start="1990" data-end="2030">no inherent notion of sequence order</strong></p>
</li>
</ul>
<h3 data-start="2032" data-end="2048"><strong data-start="2036" data-end="2048">Solution</strong></h3>
<p data-start="2049" data-end="2088">Explicitly inject position information:</p>
<pre class="overflow-visible! px-0!" data-start="2090" data-end="2154"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">Input</span></span><span> Embedding </span><span><span class="hljs-punctuation">=</span></span><span> Token Embedding + Positional Embedding
</span></span></code></div></div></pre>
<hr data-start="2156" data-end="2159">
<h2 data-start="2161" data-end="2201"><strong data-start="2164" data-end="2201">📚 Types of Positional Embeddings</strong></h2>
<hr data-start="2203" data-end="2206">
<h3 data-start="2208" data-end="2250"><strong data-start="2212" data-end="2250">1️⃣ Absolute Positional Embeddings</strong></h3>
<h4 data-start="2252" data-end="2268"><strong data-start="2257" data-end="2268">Concept</strong></h4>
<ul data-start="2269" data-end="2379">
<li data-start="2269" data-end="2317">
<p data-start="2271" data-end="2317">Each <strong data-start="2276" data-end="2294">position index</strong> has a unique embedding</p>
</li>
<li data-start="2318" data-end="2379">
<p data-start="2320" data-end="2379">Same token at different positions → different final vectors</p>
</li>
</ul>
<p data-start="2381" data-end="2393"><strong data-start="2381" data-end="2393">Example:</strong></p>
<pre class="overflow-visible! px-0!" data-start="2394" data-end="2415"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attribute">X</span></span><span> + </span><span><span class="hljs-attribute">Y</span></span><span> ≠ </span><span><span class="hljs-attribute">X</span></span><span> + Z
</span></span></code></div></div></pre>
<h4 data-start="2417" data-end="2445"><strong data-start="2422" data-end="2445">Key Characteristics</strong></h4>
<ul data-start="2446" data-end="2536">
<li data-start="2446" data-end="2474">
<p data-start="2448" data-end="2474">One embedding per position</p>
</li>
<li data-start="2475" data-end="2511">
<p data-start="2477" data-end="2511">Same dimension as token embeddings</p>
</li>
<li data-start="2512" data-end="2536">
<p data-start="2514" data-end="2536">Simple and widely used</p>
</li>
</ul>
<h4 data-start="2538" data-end="2554"><strong data-start="2543" data-end="2554">Used By</strong></h4>
<ul data-start="2555" data-end="2599">
<li data-start="2555" data-end="2577">
<p data-start="2557" data-end="2577">Original Transformer</p>
</li>
<li data-start="2578" data-end="2599">
<p data-start="2580" data-end="2599">GPT-2, GPT-3, GPT-4</p>
</li>
</ul>
<hr data-start="2601" data-end="2604">
<h3 data-start="2606" data-end="2648"><strong data-start="2610" data-end="2648">2️⃣ Relative Positional Embeddings</strong></h3>
<h4 data-start="2650" data-end="2666"><strong data-start="2655" data-end="2666">Concept</strong></h4>
<ul data-start="2667" data-end="2753">
<li data-start="2667" data-end="2704">
<p data-start="2669" data-end="2704">Encodes <strong data-start="2677" data-end="2704">distance between tokens</strong></p>
</li>
<li data-start="2705" data-end="2753">
<p data-start="2707" data-end="2753">Focuses on relative positions, not exact index</p>
</li>
</ul>
<h4 data-start="2755" data-end="2774"><strong data-start="2760" data-end="2774">Advantages</strong></h4>
<ul data-start="2775" data-end="2830">
<li data-start="2775" data-end="2798">
<p data-start="2777" data-end="2798">Better generalization</p>
</li>
<li data-start="2799" data-end="2830">
<p data-start="2801" data-end="2830">Works well for long sequences</p>
</li>
</ul>
<h4 data-start="2832" data-end="2857"><strong data-start="2837" data-end="2857">Common Use Cases</strong></h4>
<ul data-start="2858" data-end="2904">
<li data-start="2858" data-end="2874">
<p data-start="2860" data-end="2874">Long documents</p>
</li>
<li data-start="2875" data-end="2904">
<p data-start="2877" data-end="2904">Repeating sentence patterns</p>
</li>
</ul>
<hr data-start="2906" data-end="2909">
<h2 data-start="2911" data-end="2952"><strong data-start="2914" data-end="2952">⚖️ Absolute vs Relative Comparison</strong></h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">

Feature | Absolute | Relative
  --    |  --      |  --
Exact position info | ✅ | ❌
Long sequence generalization | ❌ | ✅
Used in GPT models | ✅ | ❌
Simpler to implement | ✅ | ❌

</div></div>
<p data-start="3179" data-end="3244">👉 <strong data-start="3182" data-end="3244">Most GPT models use learned absolute positional embeddings</strong></p>
<hr data-start="3246" data-end="3249">
<h2 data-start="3251" data-end="3299"><strong data-start="3254" data-end="3299">📐 Learned vs Fixed Positional Embeddings</strong></h2>
<h3 data-start="3301" data-end="3334"><strong data-start="3305" data-end="3334">Fixed Positional Encoding</strong></h3>
<ul data-start="3335" data-end="3435">
<li data-start="3335" data-end="3376">
<p data-start="3337" data-end="3376">Uses <strong data-start="3342" data-end="3376">sin/cos mathematical functions</strong></p>
</li>
<li data-start="3377" data-end="3419">
<p data-start="3379" data-end="3419">Introduced in original Transformer paper</p>
</li>
<li data-start="3420" data-end="3435">
<p data-start="3422" data-end="3435">Not trainable</p>
</li>
</ul>
<hr data-start="3437" data-end="3440">
<h3 data-start="3442" data-end="3477"><strong data-start="3446" data-end="3477">Learned Positional Encoding</strong></h3>
<ul data-start="3478" data-end="3552">
<li data-start="3478" data-end="3500">
<p data-start="3480" data-end="3500">Randomly initialized</p>
</li>
<li data-start="3501" data-end="3531">
<p data-start="3503" data-end="3531">Trained with backpropagation</p>
</li>
<li data-start="3532" data-end="3552">
<p data-start="3534" data-end="3552">Used in GPT models</p>
</li>
</ul>
<p data-start="3554" data-end="3640">✅ Both <strong data-start="3561" data-end="3581">token embeddings</strong> and <strong data-start="3586" data-end="3611">positional embeddings</strong> are <strong data-start="3616" data-end="3640">trainable parameters</strong></p>
<hr data-start="3642" data-end="3645">
<h2 data-start="3647" data-end="3690"><strong data-start="3650" data-end="3690">🛠️ Implementation Example (PyTorch)</strong></h2>
<hr data-start="3692" data-end="3695">
<h3 data-start="3697" data-end="3718"><strong data-start="3701" data-end="3718">Configuration</strong></h3>
<ul data-start="3719" data-end="3831">
<li data-start="3719" data-end="3750">
<p data-start="3721" data-end="3750"><strong data-start="3721" data-end="3741">Vocabulary size:</strong> 50,257</p>
</li>
<li data-start="3751" data-end="3783">
<p data-start="3753" data-end="3783"><strong data-start="3753" data-end="3777">Embedding dimension:</strong> 256</p>
</li>
<li data-start="3784" data-end="3809">
<p data-start="3786" data-end="3809"><strong data-start="3786" data-end="3805">Context length:</strong> 4</p>
</li>
<li data-start="3810" data-end="3831">
<p data-start="3812" data-end="3831"><strong data-start="3812" data-end="3827">Batch size:</strong> 8</p>
</li>
</ul>
<hr data-start="3833" data-end="3836">
<h3 data-start="3838" data-end="3867"><strong data-start="3842" data-end="3867">Token Embedding Layer</strong></h3>
<pre class="overflow-visible! px-0!" data-start="3869" data-end="3970"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span>token_embedding = torch.nn.Embedding(
    num_embeddings=</span><span><span class="hljs-number">50257</span></span><span>,
    embedding_dim=</span><span><span class="hljs-number">256</span></span><span>
)
</span></span></code></div></div></pre>
<p data-start="3972" data-end="3987"><strong data-start="3972" data-end="3987">Input shape</strong></p>
<pre class="overflow-visible! px-0!" data-start="3988" data-end="4001"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>8 × 4
</span></span></code></div></div></pre>
<p data-start="4003" data-end="4019"><strong data-start="4003" data-end="4019">Output shape</strong></p>
<pre class="overflow-visible! px-0!" data-start="4020" data-end="4039"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>8 × 4 × 256
</span></span></code></div></div></pre>
<hr data-start="4041" data-end="4044">
<h3 data-start="4046" data-end="4080"><strong data-start="4050" data-end="4080">Positional Embedding Layer</strong></h3>
<pre class="overflow-visible! px-0!" data-start="4082" data-end="4182"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span>position_embedding = torch.nn.Embedding(
    num_embeddings=</span><span><span class="hljs-number">4</span></span><span>,
    embedding_dim=</span><span><span class="hljs-number">256</span></span><span>
)
</span></span></code></div></div></pre>
<hr data-start="4184" data-end="4187">
<h3 data-start="4189" data-end="4218"><strong data-start="4193" data-end="4218">Generate Position IDs</strong></h3>
<pre class="overflow-visible! px-0!" data-start="4220" data-end="4311"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span>positions = torch.arange(</span><span><span class="hljs-number">0</span></span><span>, </span><span><span class="hljs-number">4</span></span><span>)
pos_embeddings = position_embedding(positions)
</span></span></code></div></div></pre>
<p data-start="4313" data-end="4322"><strong data-start="4313" data-end="4322">Shape</strong></p>
<pre class="overflow-visible! px-0!" data-start="4323" data-end="4338"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>4 × 256
</span></span></code></div></div></pre>
<hr data-start="4340" data-end="4343">
<h3 data-start="4345" data-end="4375"><strong data-start="4349" data-end="4375">Final Input Embeddings</strong></h3>
<pre class="overflow-visible! px-0!" data-start="4377" data-end="4443"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span>input_embeddings = token_embeddings + pos_embeddings
</span></span></code></div></div></pre>
<p data-start="4445" data-end="4519">Broadcasting automatically applies positional embeddings across the batch.</p>
<p data-start="4521" data-end="4536"><strong data-start="4521" data-end="4536">Final shape</strong></p>
<pre class="overflow-visible! px-0!" data-start="4537" data-end="4556"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>8 × 4 × 256
</span></span></code></div></div></pre>
<hr data-start="4558" data-end="4561">
<h2 data-start="4563" data-end="4595"><strong data-start="4566" data-end="4595">🔁 Input Pipeline Summary</strong></h2>
<pre class="overflow-visible! px-0!" data-start="4597" data-end="4734"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Raw </span><span><span class="hljs-selector-tag">Text</span></span><span>
  ↓
Tokenization
  ↓
Token IDs
  ↓
Token Embeddings
  ↓
Positional Embeddings
  ↓
</span><span><span class="hljs-selector-tag">Input</span></span><span> Embeddings
  ↓
Transformer Model</span></span></code></div></div></pre>


<img width="639" height="361" alt="Screenshot 2026-02-17 at 7 05 20 PM" src="https://github.com/user-attachments/assets/3d2c333b-0033-49e4-aa54-156398242bb1" />

<img width="730" height="402" alt="Screenshot 2026-02-17 at 7 07 28 PM" src="https://github.com/user-attachments/assets/9a691c35-af8d-4914-a192-e1ab91822e4f" />


