
<img width="602" height="243" alt="Screenshot 2026-02-21 at 9 52 56 AM" src="https://github.com/user-attachments/assets/67621c6f-6aa0-44c4-826d-5852bfec9209" />


<h1 data-start="249" data-end="312">Attention Mechanism – Foundations for Large Language Models</h1>
<p data-start="313" data-end="373"><em data-start="313" data-end="373">(Build Large Language Models from Scratch – Lecture Notes)</em></p>
<hr data-start="375" data-end="378">
<h2 data-start="380" data-end="414">1. Overview of the LLM Pipeline</h2>
<p data-start="416" data-end="509">Building a <strong data-start="427" data-end="457">Large Language Model (LLM)</strong> can be broadly divided into <strong data-start="486" data-end="508">three major stages</strong>:</p>
<h3 data-start="511" data-end="545"><strong data-start="515" data-end="545">Stage 1: Model Foundations</strong></h3>
<ol data-start="546" data-end="638">
<li data-start="546" data-end="578">
<p data-start="549" data-end="578">Data Preparation &amp; Sampling</p>
</li>
<li data-start="579" data-end="603">
<p data-start="582" data-end="603">Attention Mechanism</p>
</li>
<li data-start="604" data-end="638">
<p data-start="607" data-end="638">LLM Architecture (Transformers)</p>
</li>
</ol>
<h3 data-start="640" data-end="678"><strong data-start="644" data-end="678">Stage 2: Training &amp; Evaluation</strong></h3>
<ul data-start="679" data-end="720">
<li data-start="679" data-end="695">
<p data-start="681" data-end="695">Model training</p>
</li>
<li data-start="696" data-end="720">
<p data-start="698" data-end="720">Performance evaluation</p>
</li>
</ul>
<h3 data-start="722" data-end="750"><strong data-start="726" data-end="750">Stage 3: Fine-tuning</strong></h3>
<ul data-start="751" data-end="810">
<li data-start="751" data-end="777">
<p data-start="753" data-end="777">Task-specific adaptation</p>
</li>
<li data-start="778" data-end="810">
<p data-start="780" data-end="810">Instruction tuning / alignment</p>
</li>
</ul>
<p data-start="812" data-end="950">This lecture marks the transition from <strong data-start="851" data-end="873">data preprocessing</strong> to the <strong data-start="881" data-end="904">attention mechanism</strong>, which is the <strong data-start="919" data-end="934">core engine</strong> of modern LLMs.</p>
<hr data-start="952" data-end="955">
<h2 data-start="957" data-end="996">2. Why Attention Mechanism Is Needed</h2>
<h3 data-start="998" data-end="1019">Example Sentence:</h3>
<blockquote data-start="1020" data-end="1095">
<p data-start="1022" data-end="1095"><em data-start="1022" data-end="1095">“The cat that was sitting on the mat which was next to the dog jumped.”</em></p>
</blockquote>
<h3 data-start="1097" data-end="1121">Human Understanding:</h3>
<ul data-start="1122" data-end="1231">
<li data-start="1122" data-end="1142">
<p data-start="1124" data-end="1142"><strong data-start="1124" data-end="1136">Subject:</strong> Cat</p>
</li>
<li data-start="1143" data-end="1165">
<p data-start="1145" data-end="1165"><strong data-start="1145" data-end="1156">Action:</strong> Jumped</p>
</li>
<li data-start="1166" data-end="1231">
<p data-start="1168" data-end="1231">Even with multiple clauses, humans understand <strong data-start="1214" data-end="1230">who did what</strong>.</p>
</li>
</ul>
<h3 data-start="1233" data-end="1276">Problem for Models (Without Attention):</h3>
<ul data-start="1277" data-end="1461">
<li data-start="1277" data-end="1331">
<p data-start="1279" data-end="1331">Long sentences introduce <strong data-start="1304" data-end="1331">long-range dependencies</strong></p>
</li>
<li data-start="1332" data-end="1385">
<p data-start="1334" data-end="1353">Models may confuse:</p>
<ul data-start="1356" data-end="1385">
<li data-start="1356" data-end="1369">
<p data-start="1358" data-end="1369">Who jumped?</p>
</li>
<li data-start="1372" data-end="1385">
<p data-start="1374" data-end="1385">Cat or dog?</p>
</li>
</ul>
</li>
<li data-start="1386" data-end="1461">
<p data-start="1388" data-end="1461">Without attention, models struggle to connect <strong data-start="1434" data-end="1461">important distant words</strong></p>
</li>
</ul>
<h3 data-start="1463" data-end="1479">Key Insight:</h3>
<blockquote data-start="1480" data-end="1562">
<p data-start="1482" data-end="1562">The model must know <strong data-start="1502" data-end="1529">which words to focus on</strong> when processing a specific word.</p>
</blockquote>
<p data-start="1564" data-end="1609">This selective focus is called <strong data-start="1595" data-end="1608">Attention</strong>.</p>
<hr data-start="1611" data-end="1614">
<h2 data-start="1616" data-end="1658">3. Limitations of Earlier Models (RNNs)</h2>
<h3 data-start="1660" data-end="1698">3.1 Word-by-Word Translation Fails</h3>
<p data-start="1700" data-end="1708">Example:</p>
<ul data-start="1709" data-end="1852">
<li data-start="1709" data-end="1852">
<p data-start="1711" data-end="1729">German → English</p>
<blockquote data-start="1732" data-end="1852">
<p data-start="1734" data-end="1852"><em data-start="1734" data-end="1758">“Kannst du mir helfen”</em><br data-start="1758" data-end="1761">
Literal translation: <strong data-start="1784" data-end="1803">Can you me help</strong> ❌<br data-start="1805" data-end="1808">
Correct translation: <strong data-start="1831" data-end="1850">Can you help me</strong> ✅</p>
</blockquote>
</li>
</ul>
<p data-start="1854" data-end="1874">Languages differ in:</p>
<ul data-start="1875" data-end="1928">
<li data-start="1875" data-end="1887">
<p data-start="1877" data-end="1887">Word order</p>
</li>
<li data-start="1888" data-end="1907">
<p data-start="1890" data-end="1907">Grammar structure</p>
</li>
<li data-start="1908" data-end="1928">
<p data-start="1910" data-end="1928">Context dependency</p>
</li>
</ul>
<p data-start="1930" data-end="1975">➡️ <strong data-start="1933" data-end="1975">Word-by-word translation does not work</strong></p>
<hr data-start="1977" data-end="1980">
<h3 data-start="1982" data-end="2018">3.2 Encoder–Decoder Architecture</h3>
<p data-start="2020" data-end="2066">To solve sequence problems, models introduced:</p>
<ul data-start="2068" data-end="2162">
<li data-start="2068" data-end="2121">
<p data-start="2070" data-end="2121"><strong data-start="2070" data-end="2081">Encoder</strong>: Reads input sequence &amp; encodes meaning</p>
</li>
<li data-start="2122" data-end="2162">
<p data-start="2124" data-end="2162"><strong data-start="2124" data-end="2135">Decoder</strong>: Generates output sequence</p>
</li>
</ul>
<p data-start="2164" data-end="2250">The encoder produces a <strong data-start="2187" data-end="2205">Context Vector</strong> (final hidden state), passed to the decoder.</p>

<img width="1200" height="263" alt="Screenshot 2026-02-21 at 9 08 46 AM" src="https://github.com/user-attachments/assets/ad826a4c-7546-4c16-9ce3-d0b673750908" />


<hr data-start="2252" data-end="2255">
<h3 data-start="2257" data-end="2297">3.3 Recurrent Neural Networks (RNNs)</h3>
<p data-start="2299" data-end="2320"><strong data-start="2299" data-end="2318">Key innovation:</strong></p>
<ul data-start="2321" data-end="2359">
<li data-start="2321" data-end="2359">
<p data-start="2323" data-end="2359">Hidden State = memory of past tokens</p>
</li>
</ul>
<p data-start="2361" data-end="2378"><strong data-start="2361" data-end="2378">How it works:</strong></p>
<ul data-start="2379" data-end="2501">
<li data-start="2379" data-end="2416">
<p data-start="2381" data-end="2416">Input tokens processed sequentially</p>
</li>
<li data-start="2417" data-end="2452">
<p data-start="2419" data-end="2452">Hidden state updated at each step</p>
</li>
<li data-start="2453" data-end="2501">
<p data-start="2455" data-end="2501">Final hidden state summarizes the entire input</p>
</li>
</ul>
<hr data-start="2503" data-end="2506">
<h3 data-start="2508" data-end="2537">❌ Major Problem with RNNs</h3>
<blockquote data-start="2539" data-end="2602">
<p data-start="2541" data-end="2602"><strong data-start="2541" data-end="2602">All information is compressed into one final hidden state</strong></p>
</blockquote>
<p data-start="2604" data-end="2611">Issues:</p>
<ul data-start="2612" data-end="2744">
<li data-start="2612" data-end="2661">
<p data-start="2614" data-end="2661">Decoder <strong data-start="2622" data-end="2661">cannot access earlier hidden states</strong></p>
</li>
<li data-start="2662" data-end="2701">
<p data-start="2664" data-end="2701">Long sentences cause <strong data-start="2685" data-end="2701">context loss</strong></p>
</li>
<li data-start="2702" data-end="2744">
<p data-start="2704" data-end="2744">Important early information is forgotten</p>
</li>
</ul>
<p data-start="2746" data-end="2754">Example:</p>
<ul data-start="2755" data-end="2807">
<li data-start="2755" data-end="2807">
<p data-start="2757" data-end="2807">When decoding “jumped”, the model may forget “cat”</p>
</li>
</ul>
<p data-start="2809" data-end="2896">This inability to capture <strong data-start="2835" data-end="2862">long-range dependencies</strong> is the critical weakness of RNNs.</p>
<hr data-start="2898" data-end="2901">
<h2 data-start="2903" data-end="2948">4. Birth of the Attention Mechanism (2014)</h2>
<h3 data-start="2950" data-end="3001">Bahdanau Attention (Neural Machine Translation)</h3>
<p data-start="3003" data-end="3017"><strong data-start="3003" data-end="3017">Core Idea:</strong></p>
<blockquote data-start="3018" data-end="3108">
<p data-start="3020" data-end="3108">The decoder should have access to <strong data-start="3054" data-end="3083">all encoder hidden states</strong>, not just the final one.</p>
</blockquote>
<h3 data-start="3110" data-end="3149">How Attention Fixes RNN Limitations</h3>
<p data-start="3151" data-end="3173">At each decoding step:</p>
<ul data-start="3174" data-end="3292">
<li data-start="3174" data-end="3213">
<p data-start="3176" data-end="3213">Decoder looks at <strong data-start="3193" data-end="3213">all input tokens</strong></p>
</li>
<li data-start="3214" data-end="3259">
<p data-start="3216" data-end="3259">Assigns <strong data-start="3224" data-end="3245">attention weights</strong> to each token</p>
</li>
<li data-start="3260" data-end="3292">
<p data-start="3262" data-end="3292">Focuses more on relevant words</p>
</li>
</ul>
<p data-start="3294" data-end="3302">Example:</p>
<ul data-start="3303" data-end="3396">
<li data-start="3303" data-end="3396">
<p data-start="3305" data-end="3329">Translating <strong data-start="3317" data-end="3329">“jumped”</strong></p>
<ul data-start="3332" data-end="3396">
<li data-start="3332" data-end="3356">
<p data-start="3334" data-end="3356">High attention → <em data-start="3351" data-end="3356">cat</em></p>
</li>
<li data-start="3359" data-end="3396">
<p data-start="3361" data-end="3396">Low attention → less relevant words</p>
</li>
</ul>
</li>
</ul>

<img width="1400" height="300" alt="Screenshot 2026-02-21 at 9 16 49 AM" src="https://github.com/user-attachments/assets/ff9d4aca-3176-4d4a-9e91-9f820a4b4c60" />


<img width="1000" height="382" alt="Screenshot 2026-02-21 at 9 24 42 AM" src="https://github.com/user-attachments/assets/6178f2e2-3026-4d30-be25-949a004c7019" />

<img width="653" height="449" alt="Screenshot 2026-02-21 at 9 50 58 AM" src="https://github.com/user-attachments/assets/d5ff086f-aa03-47a4-a6ba-745e1236cb0d" />



<hr data-start="3398" data-end="3401">
<h3 data-start="3403" data-end="3437">Key Concept: <strong data-start="3420" data-end="3437">Dynamic Focus</strong></h3>
<ul data-start="3439" data-end="3583">
<li data-start="3439" data-end="3483">
<p data-start="3441" data-end="3483">Attention changes <strong data-start="3459" data-end="3483">for each output word</strong></p>
</li>
<li data-start="3484" data-end="3533">
<p data-start="3486" data-end="3533">Different input words matter at different times</p>
</li>
<li data-start="3534" data-end="3583">
<p data-start="3536" data-end="3583">Enables learning of <strong data-start="3556" data-end="3583">long-range dependencies</strong></p>
</li>
</ul>
<hr data-start="3585" data-end="3588">
<h2 data-start="3590" data-end="3615">5. Impact of Attention</h2>
<h3 data-start="3617" data-end="3632">Advantages:</h3>
<ul data-start="3633" data-end="3770">
<li data-start="3633" data-end="3660">
<p data-start="3635" data-end="3660">No information bottleneck</p>
</li>
<li data-start="3661" data-end="3696">
<p data-start="3663" data-end="3696">Better handling of long sentences</p>
</li>
<li data-start="3697" data-end="3734">
<p data-start="3699" data-end="3734">Learns word alignment automatically</p>
</li>
<li data-start="3735" data-end="3770">
<p data-start="3737" data-end="3770">Captures context more effectively</p>
</li>
</ul>
<h3 data-start="3772" data-end="3795">Historical Timeline</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Year | Advancement
-- | --
1980s | Recurrent Neural Networks (RNNs)
1997 | LSTM (solved vanishing gradients)
2014 | Bahdanau Attention
2017 | Transformers – Attention Is All You Need

</div></div>
<p data-start="4015" data-end="4075">Attention became the <strong data-start="4036" data-end="4059">core building block</strong> of modern LLMs.</p>
<hr data-start="4077" data-end="4080">
<h2 data-start="4082" data-end="4120">6. Self-Attention (Transformer Era)</h2>
<h3 data-start="4122" data-end="4149">What Is Self-Attention?</h3>
<blockquote data-start="4151" data-end="4229">
<p data-start="4153" data-end="4229">A mechanism where <strong data-start="4171" data-end="4229">tokens attend to other tokens within the same sequence</strong></p>
</blockquote>
<p data-start="4231" data-end="4260">Unlike translation attention:</p>
<ul data-start="4261" data-end="4360">
<li data-start="4261" data-end="4292">
<p data-start="4263" data-end="4292">No encoder-decoder separation</p>
</li>
<li data-start="4293" data-end="4310">
<p data-start="4295" data-end="4310">Single sequence</p>
</li>
<li data-start="4311" data-end="4360">
<p data-start="4313" data-end="4360">Tokens learn relationships <strong data-start="4340" data-end="4360">among themselves</strong></p>
</li>
</ul>
<h3 data-start="4362" data-end="4392">Why Self-Attention Matters</h3>
<p data-start="4394" data-end="4409">LLMs primarily:</p>
<ul data-start="4410" data-end="4498">
<li data-start="4410" data-end="4437">
<p data-start="4412" data-end="4437">Predict the <strong data-start="4424" data-end="4437">next word</strong></p>
</li>
<li data-start="4438" data-end="4498">
<p data-start="4440" data-end="4498">Require understanding of relationships within the sentence</p>
</li>
</ul>
<p data-start="4500" data-end="4508">Example:</p>
<blockquote data-start="4509" data-end="4550">
<p data-start="4511" data-end="4550">“The dog chased the cat and it jumped.”</p>
</blockquote>
<ul data-start="4552" data-end="4597">
<li data-start="4552" data-end="4597">
<p data-start="4554" data-end="4597">“it” should attend more to <strong data-start="4581" data-end="4588">cat</strong>, not dog</p>
</li>
</ul>
<p data-start="4599" data-end="4641">Self-attention enables this understanding.</p>

<img width="402" height="327" alt="Screenshot 2026-02-21 at 9 55 00 AM" src="https://github.com/user-attachments/assets/c05acb22-9a2b-41c0-aa7e-d83b15b17fcd" />

<hr data-start="4643" data-end="4646">
<h2 data-start="4648" data-end="4697">7. Types of Attention (Planned Lecture Series)</h2>
<p data-start="4699" data-end="4772">The attention mechanism will be taught <strong data-start="4738" data-end="4754">step by step</strong>, not all at once:</p>
<ol data-start="4774" data-end="5132">
<li data-start="4774" data-end="4859">
<p data-start="4777" data-end="4806"><strong data-start="4777" data-end="4806">Simplified Self-Attention</strong></p>
<ul data-start="4810" data-end="4859">
<li data-start="4810" data-end="4832">
<p data-start="4812" data-end="4832">No trainable weights</p>
</li>
<li data-start="4836" data-end="4859">
<p data-start="4838" data-end="4859">Conceptual foundation</p>
</li>
</ul>
</li>
<li data-start="4861" data-end="4919">
<p data-start="4864" data-end="4882"><strong data-start="4864" data-end="4882">Self-Attention</strong></p>
<ul data-start="4886" data-end="4919">
<li data-start="4886" data-end="4919">
<p data-start="4888" data-end="4919">Introduces learnable parameters</p>
</li>
</ul>
</li>
<li data-start="4921" data-end="5003">
<p data-start="4924" data-end="4944"><strong data-start="4924" data-end="4944">Causal Attention</strong></p>
<ul data-start="4948" data-end="5003">
<li data-start="4948" data-end="4969">
<p data-start="4950" data-end="4969">Masks future tokens</p>
</li>
<li data-start="4973" data-end="5003">
<p data-start="4975" data-end="5003">Enables next-word prediction</p>
</li>
</ul>
</li>
<li data-start="5005" data-end="5132">
<p data-start="5008" data-end="5032"><strong data-start="5008" data-end="5032">Multi-Head Attention</strong></p>
<ul data-start="5036" data-end="5132">
<li data-start="5036" data-end="5062">
<p data-start="5038" data-end="5062">Multiple attention heads</p>
</li>
<li data-start="5066" data-end="5100">
<p data-start="5068" data-end="5100">Parallel representation learning</p>
</li>
<li data-start="5104" data-end="5132">
<p data-start="5106" data-end="5132">Core of GPT &amp; Transformers</p>
</li>
</ul>
</li>
</ol>
<p data-start="5134" data-end="5147">Each will be:</p>
<ul data-start="5148" data-end="5215">
<li data-start="5148" data-end="5174">
<p data-start="5150" data-end="5174">Explained mathematically</p>
</li>
<li data-start="5175" data-end="5215">
<p data-start="5177" data-end="5215">Implemented <strong data-start="5189" data-end="5215">from scratch in Python</strong></p>
</li>
</ul>
<hr data-start="5217" data-end="5220">
<h2 data-start="5222" data-end="5241">8. Key Takeaways</h2>
<ul data-start="5243" data-end="5541">
<li data-start="5243" data-end="5285">
<p data-start="5245" data-end="5285">RNNs fail due to <strong data-start="5262" data-end="5285">context compression</strong></p>
</li>
<li data-start="5286" data-end="5382">
<p data-start="5288" data-end="5305">Attention allows:</p>
<ul data-start="5308" data-end="5382">
<li data-start="5308" data-end="5346">
<p data-start="5310" data-end="5346">Selective access to all input tokens</p>
</li>
<li data-start="5349" data-end="5382">
<p data-start="5351" data-end="5382">Dynamic weighting of importance</p>
</li>
</ul>
</li>
<li data-start="5383" data-end="5431">
<p data-start="5385" data-end="5431">Self-attention is the backbone of Transformers</p>
</li>
<li data-start="5432" data-end="5478">
<p data-start="5434" data-end="5478">A small idea led to a <strong data-start="5456" data-end="5478">revolution in LLMs</strong></p>
</li>
<li data-start="5479" data-end="5541">
<p data-start="5481" data-end="5541">Understanding attention is <strong data-start="5508" data-end="5521">mandatory</strong> before LLM training</p>
</li>
</ul>
<hr data-start="5543" data-end="5546">
<h2 data-start="5548" data-end="5565">9. What’s Next</h2>
<p data-start="5567" data-end="5590">Upcoming lectures will:</p>
<ul data-start="5591" data-end="5741">
<li data-start="5591" data-end="5634">
<p data-start="5593" data-end="5634">Build attention <strong data-start="5609" data-end="5634">from first principles</strong></p>
</li>
<li data-start="5635" data-end="5662">
<p data-start="5637" data-end="5662">Avoid black-box libraries</p>
</li>
<li data-start="5663" data-end="5699">
<p data-start="5665" data-end="5699">Strengthen theoretical foundations</p>
</li>
<li data-start="5700" data-end="5741">
<p data-start="5702" data-end="5741">Implement everything manually in Python</p>
</li>
</ul>
<blockquote data-start="5743" data-end="5813">
<p data-start="5745" data-end="5813"><strong data-start="5745" data-end="5754">Goal:</strong> Not just to use LLMs, but to <strong data-start="5784" data-end="5813">understand and build them</strong></p></blockquote>