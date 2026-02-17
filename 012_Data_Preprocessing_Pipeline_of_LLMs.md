
<img width="739" height="273" alt="Screenshot 2026-02-17 at 7 40 59 PM" src="https://github.com/user-attachments/assets/623ec7e8-b4db-4f4a-8807-55b0113d2b5d" />

<img width="208" height="273" alt="Screenshot 2026-02-17 at 7 41 29 PM" src="https://github.com/user-attachments/assets/1ea71423-5059-4bce-9c26-40c0ca03eaaf" />

<h1 data-start="226" data-end="274">📘 Building the LLM Data Processing Pipeline</h1>
<h3 data-start="275" data-end="330">From Raw Text to Transformer-Ready Input Embeddings</h3>
<hr data-start="332" data-end="335">
<h2 data-start="337" data-end="392">1. Introduction: Why Data Processing Matters in LLMs</h2>
<p data-start="394" data-end="554">When people study Large Language Models (LLMs), they often focus on <strong data-start="462" data-end="515">transformer architecture, attention, and training</strong>, while <strong data-start="523" data-end="553">data processing is ignored</strong>.</p>
<p data-start="556" data-end="647">In reality, <strong data-start="568" data-end="630">data preprocessing is one of the most critical foundations</strong> of a strong LLM.</p>
<p data-start="649" data-end="731">LLMs <strong data-start="654" data-end="689">do not understand text directly</strong>.<br data-start="690" data-end="693">
They operate on <strong data-start="709" data-end="730">numbers (vectors)</strong>.</p>
<p data-start="733" data-end="840">Therefore, <strong data-start="744" data-end="805">raw text must pass through multiple transformation stages</strong> before it can be fed into a model.</p>
<hr data-start="842" data-end="845">
<h2 data-start="847" data-end="883">2. High-Level LLM Training Stages</h2>
<p data-start="885" data-end="939">LLM development typically happens in <strong data-start="922" data-end="938">three stages</strong>:</p>
<ol data-start="941" data-end="1177">
<li data-start="941" data-end="1027">
<p data-start="944" data-end="969"><strong data-start="944" data-end="969">Stage 1 – Foundations</strong></p>
<ul data-start="973" data-end="1027">
<li data-start="973" data-end="991">
<p data-start="975" data-end="991">Data preparation</p>
</li>
<li data-start="995" data-end="1009">
<p data-start="997" data-end="1009">Tokenization</p>
</li>
<li data-start="1013" data-end="1027">
<p data-start="1015" data-end="1027">Embeddings</p>
</li>
</ul>
</li>
<li data-start="1028" data-end="1097">
<p data-start="1031" data-end="1056"><strong data-start="1031" data-end="1056">Stage 2 – Pretraining</strong></p>
<ul data-start="1060" data-end="1097">
<li data-start="1060" data-end="1097">
<p data-start="1062" data-end="1097">Large-scale unsupervised learning</p>
</li>
</ul>
</li>
<li data-start="1098" data-end="1177">
<p data-start="1101" data-end="1126"><strong data-start="1101" data-end="1126">Stage 3 – Fine-tuning</strong></p>
<ul data-start="1130" data-end="1177">
<li data-start="1130" data-end="1150">
<p data-start="1132" data-end="1150">Instruction tuning</p>
</li>
<li data-start="1154" data-end="1177">
<p data-start="1156" data-end="1177">Alignment (RLHF, SFT)</p>
</li>
</ul>
</li>
</ol>
<p data-start="1179" data-end="1249">📌 This document focuses on <strong data-start="1207" data-end="1248">Stage 1: Data Processing &amp; Embeddings</strong>.</p>
<hr data-start="1251" data-end="1254">
<h2 data-start="1256" data-end="1302">3. Overview of the Data Processing Pipeline</h2>
<p data-start="1304" data-end="1379">The complete preprocessing pipeline consists of <strong data-start="1352" data-end="1378">four fundamental steps</strong>:</p>
<ol data-start="1381" data-end="1497">
<li data-start="1381" data-end="1400">
<p data-start="1384" data-end="1400"><strong data-start="1384" data-end="1400">Tokenization</strong></p>
</li>
<li data-start="1401" data-end="1424">
<p data-start="1404" data-end="1424"><strong data-start="1404" data-end="1424">Token Embeddings</strong></p>
</li>
<li data-start="1425" data-end="1453">
<p data-start="1428" data-end="1453"><strong data-start="1428" data-end="1453">Positional Embeddings</strong></p>
</li>
<li data-start="1454" data-end="1497">
<p data-start="1457" data-end="1497"><strong data-start="1457" data-end="1497">Input Embeddings (Final Model Input)</strong></p>
</li>
</ol>
<pre class="overflow-visible! px-0!" data-start="1499" data-end="1624"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Raw </span><span><span class="hljs-selector-tag">Text</span></span><span>
 → Tokenization
 → Token IDs
 → Token Embeddings
 → Positional Embeddings
 → </span><span><span class="hljs-selector-tag">Input</span></span><span> Embeddings
 → Transformer
</span></span></code></div></div></pre>
<hr data-start="1626" data-end="1629">
<h2 data-start="1631" data-end="1678">4. Tokenization: Converting Text into Tokens</h2>
<h3 data-start="1680" data-end="1705">What Is Tokenization?</h3>
<p data-start="1707" data-end="1794">Tokenization is the process of <strong data-start="1738" data-end="1775">splitting text into smaller units</strong> called <strong data-start="1783" data-end="1793">tokens</strong>.</p>
<p data-start="1796" data-end="1810">Tokens can be:</p>
<ul data-start="1811" data-end="1860">
<li data-start="1811" data-end="1818">
<p data-start="1813" data-end="1818">Words</p>
</li>
<li data-start="1819" data-end="1829">
<p data-start="1821" data-end="1829">Subwords</p>
</li>
<li data-start="1830" data-end="1842">
<p data-start="1832" data-end="1842">Characters</p>
</li>
<li data-start="1843" data-end="1860">
<p data-start="1845" data-end="1860">Special symbols</p>
</li>
</ul>
<hr data-start="1862" data-end="1865">
<h2 data-start="1867" data-end="1911">5. Word-Based Tokenization (From Scratch)</h2>
<h3 data-start="1913" data-end="1924">Process</h3>
<ol data-start="1926" data-end="2102">
<li data-start="1926" data-end="1964">
<p data-start="1929" data-end="1964">Read a text document (e.g., a book)</p>
</li>
<li data-start="1965" data-end="2018">
<p data-start="1968" data-end="1985">Split text using:</p>
<ul data-start="1989" data-end="2018">
<li data-start="1989" data-end="2001">
<p data-start="1991" data-end="2001">Whitespace</p>
</li>
<li data-start="2005" data-end="2018">
<p data-start="2007" data-end="2018">Punctuation</p>
</li>
</ul>
</li>
<li data-start="2019" data-end="2058">
<p data-start="2022" data-end="2058">Remove unnecessary whitespace tokens</p>
</li>
<li data-start="2059" data-end="2102">
<p data-start="2062" data-end="2102">Treat punctuation as <strong data-start="2083" data-end="2102">separate tokens</strong></p>
</li>
</ol>
<h3 data-start="2104" data-end="2115">Example</h3>
<pre class="overflow-visible! px-0!" data-start="2117" data-end="2140"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-string">"Hello, world!"</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2142" data-end="2149">Tokens:</p>
<pre class="overflow-visible! px-0!" data-start="2150" data-end="2186"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-selector-attr">[<span class="hljs-string">"Hello"</span></span></span><span>, </span><span><span class="hljs-string">","</span></span><span>, </span><span><span class="hljs-string">"world"</span></span><span>, </span><span><span class="hljs-string">"!"</span></span><span>]
</span></span></code></div></div></pre>
<hr data-start="2188" data-end="2191">
<h2 data-start="2193" data-end="2222">6. Vocabulary Construction</h2>
<p data-start="2224" data-end="2243">After tokenization:</p>
<ol data-start="2245" data-end="2348">
<li data-start="2245" data-end="2271">
<p data-start="2248" data-end="2271">Remove duplicate tokens</p>
</li>
<li data-start="2272" data-end="2301">
<p data-start="2275" data-end="2301">Sort tokens alphabetically</p>
</li>
<li data-start="2302" data-end="2348">
<p data-start="2305" data-end="2348">Assign <strong data-start="2312" data-end="2334">unique integer IDs</strong> to each token</p>
</li>
</ol>
<p data-start="2350" data-end="2380">This creates a <strong data-start="2365" data-end="2379">vocabulary</strong>:</p>
<pre class="overflow-visible! px-0!" data-start="2382" data-end="2444"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"!"</span></span><span> </span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">0</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">","</span></span><span> </span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">1</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"Hello"</span></span><span> </span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">2</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"world"</span></span><span> </span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">3</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2446" data-end="2488">📌 LLMs work with <strong data-start="2464" data-end="2477">token IDs</strong>, not text.</p>
<hr data-start="2490" data-end="2493">
<h2 data-start="2495" data-end="2534">7. Tokenizer Class (Encode &amp; Decode)</h2>
<p data-start="2536" data-end="2576">A tokenizer provides two core functions:</p>
<h3 data-start="2578" data-end="2588">Encode</h3>
<ul data-start="2589" data-end="2616">
<li data-start="2589" data-end="2616">
<p data-start="2591" data-end="2616">Converts text → token IDs</p>
</li>
</ul>
<h3 data-start="2618" data-end="2628">Decode</h3>
<ul data-start="2629" data-end="2656">
<li data-start="2629" data-end="2656">
<p data-start="2631" data-end="2656">Converts token IDs → text</p>
</li>
</ul>
<p data-start="2658" data-end="2721">This allows <strong data-start="2670" data-end="2695">round-trip conversion</strong> between text and numbers.</p>
<hr data-start="2723" data-end="2726">
<h2 data-start="2728" data-end="2769">8. The Out-of-Vocabulary (OOV) Problem</h2>
<h3 data-start="2771" data-end="2782">Problem</h3>
<p data-start="2784" data-end="2839">If a word is <strong data-start="2797" data-end="2822">not in the vocabulary</strong>, encoding fails.</p>
<p data-start="2841" data-end="2849">Example:</p>
<pre class="overflow-visible! px-0!" data-start="2850" data-end="2897"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-string">"hello"</span></span><span>  (not present </span><span><span class="hljs-keyword">in</span></span><span> training </span><span><span class="hljs-keyword">data</span></span><span>)
</span></span></code></div></div></pre>
<hr data-start="2899" data-end="2902">
<h2 data-start="2904" data-end="2924">9. Special Tokens</h2>
<p data-start="2926" data-end="2988">To fix OOV and document separation, we add <strong data-start="2969" data-end="2987">special tokens</strong>:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Token | Purpose
-- | --
`< | unk
`< | endoftext

</div></div>
<hr data-start="5154" data-end="5157">
<h2 data-start="5159" data-end="5186">18. Dataset &amp; DataLoader</h2>
<p data-start="5188" data-end="5236">Using <strong data-start="5194" data-end="5235"><span class="hover:entity-accent entity-underline inline cursor-pointer align-baseline"><span class="whitespace-normal">PyTorch</span></span></strong>:</p>
<ul data-start="5238" data-end="5378">
<li data-start="5238" data-end="5308">
<p data-start="5240" data-end="5271">Convert full token stream into:</p>
<ul data-start="5274" data-end="5308">
<li data-start="5274" data-end="5289">
<p data-start="5276" data-end="5289">Input tensors</p>
</li>
<li data-start="5292" data-end="5308">
<p data-start="5294" data-end="5308">Target tensors</p>
</li>
</ul>
</li>
<li data-start="5309" data-end="5378">
<p data-start="5311" data-end="5330">DataLoader handles:</p>
<ul data-start="5333" data-end="5378">
<li data-start="5333" data-end="5343">
<p data-start="5335" data-end="5343">Batching</p>
</li>
<li data-start="5346" data-end="5357">
<p data-start="5348" data-end="5357">Shuffling</p>
</li>
<li data-start="5360" data-end="5378">
<p data-start="5362" data-end="5378">Parallel loading</p>
</li>
</ul>
</li>
</ul>
<hr data-start="5380" data-end="5383">
<h2 data-start="5385" data-end="5420">19. Why Token IDs Are Not Enough</h2>
<p data-start="5422" data-end="5453">Token IDs are <strong data-start="5436" data-end="5452">just numbers</strong>.</p>
<p data-start="5455" data-end="5463">Example:</p>
<pre class="overflow-visible! px-0!" data-start="5464" data-end="5493"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attr">cat</span></span><span> = </span><span><span class="hljs-number">34</span></span><span>
</span><span><span class="hljs-attr">kitten</span></span><span> = </span><span><span class="hljs-number">812</span></span><span>
</span></span></code></div></div></pre>
<p data-start="5495" data-end="5531">❌ No semantic relationship captured.</p>
<hr data-start="5533" data-end="5536">
<h2 data-start="5538" data-end="5561">20. Token Embeddings</h2>
<p data-start="5563" data-end="5620">Token embeddings map each token ID to a <strong data-start="5603" data-end="5619">dense vector</strong>.</p>
<h3 data-start="5622" data-end="5634">Key Idea</h3>
<ul data-start="5635" data-end="5694">
<li data-start="5635" data-end="5668">
<p data-start="5637" data-end="5668">Similar words → similar vectors</p>
</li>
<li data-start="5669" data-end="5694">
<p data-start="5671" data-end="5694">Learned during training</p>
</li>
</ul>
<p data-start="5696" data-end="5704">Example:</p>
<pre class="overflow-visible! px-0!" data-start="5705" data-end="5737"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>dog ≈ </span><span><span class="hljs-built_in">cat</span></span><span>
apple ≈ banana
</span></span></code></div></div></pre>
<hr data-start="5739" data-end="5742">
<h2 data-start="5744" data-end="5767">21. Embedding Matrix</h2>
<p data-start="5769" data-end="5810">An embedding layer is a <strong data-start="5793" data-end="5809">lookup table</strong>:</p>
<pre class="overflow-visible! px-0!" data-start="5812" data-end="5848"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>[</span><span><span class="hljs-meta">vocab_size × embedding_dim</span></span><span>]
</span></span></code></div></div></pre>
<p data-start="5850" data-end="5870">Example (GPT-style):</p>
<ul data-start="5871" data-end="5909">
<li data-start="5871" data-end="5887">
<p data-start="5873" data-end="5887">vocab ≈ 50,000</p>
</li>
<li data-start="5888" data-end="5909">
<p data-start="5890" data-end="5909">embedding dim ≈ 768</p>
</li>
</ul>
<p data-start="5911" data-end="5946">Each token ID retrieves one vector.</p>
<hr data-start="5948" data-end="5951">
<h2 data-start="5953" data-end="5988">22. Token Embedding Output Shape</h2>
<p data-start="5990" data-end="5996">Given:</p>
<ul data-start="5997" data-end="6054">
<li data-start="5997" data-end="6013">
<p data-start="5999" data-end="6013">Batch size = 8</p>
</li>
<li data-start="6014" data-end="6032">
<p data-start="6016" data-end="6032">Context size = 4</p>
</li>
<li data-start="6033" data-end="6054">
<p data-start="6035" data-end="6054">Embedding dim = 256</p>
</li>
</ul>
<p data-start="6056" data-end="6063">Output:</p>
<pre class="overflow-visible! px-0!" data-start="6064" data-end="6085"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>[</span><span><span class="hljs-meta">8 × 4 × 256</span></span><span>]
</span></span></code></div></div></pre>
<hr data-start="6087" data-end="6090">
<h2 data-start="6092" data-end="6135">23. Why Positional Embeddings Are Needed</h2>
<p data-start="6137" data-end="6178">Token embeddings <strong data-start="6154" data-end="6177">do not encode order</strong>.</p>
<pre class="overflow-visible! px-0!" data-start="6180" data-end="6215"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-string">"The cat sat"</span></span><span>
</span><span><span class="hljs-string">"Sat the cat"</span></span><span>
</span></span></code></div></div></pre>
<p data-start="6217" data-end="6251">Same tokens → different meanings ❌</p>
<hr data-start="6253" data-end="6256">
<h2 data-start="6258" data-end="6286">24. Positional Embeddings</h2>
<p data-start="6288" data-end="6333">Positional embeddings encode <strong data-start="6317" data-end="6332">token order</strong>.</p>
<h3 data-start="6335" data-end="6348">GPT Uses:</h3>
<ul data-start="6349" data-end="6385">
<li data-start="6349" data-end="6385">
<p data-start="6351" data-end="6385"><strong data-start="6351" data-end="6385">Absolute positional embeddings</strong></p>
</li>
</ul>
<p data-start="6387" data-end="6405">For each position:</p>
<pre class="overflow-visible! px-0!" data-start="6406" data-end="6470"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-type">Final</span></span><span> </span><span><span class="hljs-variable">embedding</span></span><span> </span><span><span class="hljs-operator">=</span></span><span> Token embedding + Positional embedding
</span></span></code></div></div></pre>
<hr data-start="6472" data-end="6475">
<h2 data-start="6477" data-end="6511">25. Positional Embedding Matrix</h2>
<p data-start="6513" data-end="6516">If:</p>
<ul data-start="6517" data-end="6557">
<li data-start="6517" data-end="6535">
<p data-start="6519" data-end="6535">Context size = 4</p>
</li>
<li data-start="6536" data-end="6557">
<p data-start="6538" data-end="6557">Embedding dim = 256</p>
</li>
</ul>
<p data-start="6559" data-end="6566">Matrix:</p>
<pre class="overflow-visible! px-0!" data-start="6567" data-end="6584"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>[</span><span><span class="hljs-meta">4 × 256</span></span><span>]
</span></span></code></div></div></pre>
<p data-start="6586" data-end="6641">Broadcasted across batch and added to token embeddings.</p>
<hr data-start="6643" data-end="6646">
<h2 data-start="6648" data-end="6677">26. Final Input Embeddings</h2>
<p data-start="6679" data-end="6691">Final shape:</p>
<pre class="overflow-visible! px-0!" data-start="6692" data-end="6743"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>[</span><span><span class="hljs-meta">batch_size × context_size × embedding_dim</span></span><span>]
</span></span></code></div></div></pre>
<p data-start="6745" data-end="6814">These embeddings are passed directly into the <strong data-start="6791" data-end="6813">Transformer blocks</strong>.</p>
<hr data-start="6816" data-end="6819">
<h2 data-start="6821" data-end="6853">27. Complete Pipeline Summary</h2>
<pre class="overflow-visible! px-0!" data-start="6855" data-end="7012"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Raw </span><span><span class="hljs-selector-tag">Text</span></span><span>
 → BPE Tokenization
 → Token IDs
 → </span><span><span class="hljs-selector-tag">Input</span></span><span>–Target Pairs
 → Token Embeddings
 → Positional Embeddings
 → </span><span><span class="hljs-selector-tag">Input</span></span><span> Embeddings
 → Transformer (GPT)
</span></span></code></div></div></pre>
<hr data-start="7014" data-end="7017">
<h2 data-start="7019" data-end="7039">28. Key Takeaways</h2>
<ul data-start="7041" data-end="7305">
<li data-start="7041" data-end="7078">
<p data-start="7043" data-end="7078">Data processing is <strong data-start="7062" data-end="7078">not optional</strong></p>
</li>
<li data-start="7079" data-end="7119">
<p data-start="7081" data-end="7119">Word tokenization is only for learning</p>
</li>
<li data-start="7120" data-end="7150">
<p data-start="7122" data-end="7150">BPE is the industry standard</p>
</li>
<li data-start="7151" data-end="7184">
<p data-start="7153" data-end="7184">Token embeddings encode meaning</p>
</li>
<li data-start="7185" data-end="7221">
<p data-start="7187" data-end="7221">Positional embeddings encode order</p>
</li>
<li data-start="7222" data-end="7263">
<p data-start="7224" data-end="7263">Both embeddings are <strong data-start="7244" data-end="7263">learned jointly</strong></p>
</li>
<li data-start="7264" data-end="7305">
<p data-start="7266" data-end="7305">Everything before attention <strong data-start="7294" data-end="7305">matters</strong></p></li></ul>