

<h2>General Formula in Attention</h2>

<p>You asked about the general formula in Attention:</p>

<p>If</p>

<p>
X ∈ R<sup>(n × d<sub>model</sub>)</sup>
</p>

<p>Then</p>

<p>
W<sub>Q</sub> ∈ R<sup>(d<sub>model</sub> × d<sub>q</sub>)</sup><br>
W<sub>K</sub> ∈ R<sup>(d<sub>model</sub> × d<sub>k</sub>)</sup><br>
W<sub>V</sub> ∈ R<sup>(d<sub>model</sub> × d<sub>v</sub>)</sup>
</p>

<p>with constraint</p>

<p>
d<sub>q</sub> = d<sub>k</sub>
</p>

<h2>1. Meaning of Each Symbol</h2>

<h3>Input Matrix</h3>

<p>
X ∈ R<sup>(n × d<sub>model</sub>)</sup>
</p>

<p>Where:</p>

<table border="1">
<tr>
<th>Symbol</th>
<th>Meaning</th>
</tr>

<tr>
<td>n</td>
<td>number of tokens (words)</td>
</tr>

<tr>
<td>d<sub>model</sub></td>
<td>embedding dimension</td>
</tr>

</table>

<h3>Example Sentence</h3>

<p>
"The clever fox jumped on lazy fox"
</p>

<p>Tokens:</p>

<ul>
<li>The</li>
<li>clever</li>
<li>fox</li>
<li>jumped</li>
<li>on</li>
<li>lazy</li>
<li>fox</li>
</ul>

<p>
n = 7 tokens
</p>

<p>
Suppose embedding size:
</p>

<p>
d<sub>model</sub> = 5
</p>

<p>
So
</p>

<p>
X = 7 × 5
</p>

<h3>Matrix Form</h3>

<table border="1">
<tr>
<th>Token</th>
<th>f1</th>
<th>f2</th>
<th>f3</th>
<th>f4</th>
<th>f5</th>
</tr>

<tr>
<td>The</td>
<td></td><td></td><td></td><td></td><td></td>
</tr>

<tr>
<td>clever</td>
<td></td><td></td><td></td><td></td><td></td>
</tr>

<tr>
<td>fox</td>
<td></td><td></td><td></td><td></td><td></td>
</tr>

<tr>
<td>jumped</td>
<td></td><td></td><td></td><td></td><td></td>
</tr>

<tr>
<td>on</td>
<td></td><td></td><td></td><td></td><td></td>
</tr>

<tr>
<td>lazy</td>
<td></td><td></td><td></td><td></td><td></td>
</tr>

<tr>
<td>fox</td>
<td></td><td></td><td></td><td></td><td></td>
</tr>

</table>

<p>Each word has 5 features.</p>

<h2>2. Why We Need Q, K, V</h2>

<p>Self-attention works like this:</p>

<p>Each word asks:</p>

<p><b>Which other words are important for me?</b></p>

<p>To do this we compute:</p>

<ul>
<li><b>Query (Q)</b> → what I am searching for</li>
<li><b>Key (K)</b> → what I contain</li>
<li><b>Value (V)</b> → information to pass</li>
</ul>

<h2>3. Linear Projection</h2>

<p>We transform embeddings using weight matrices.</p>

<p>
Q = XW<sub>Q</sub>
</p>

<p>
K = XW<sub>K</sub>
</p>

<p>
V = XW<sub>V</sub>
</p>

<h2>4. Why is W<sub>Q</sub> = d<sub>model</sub> × d<sub>q</sub> ?</h2>

<p>Matrix multiplication rule:</p>

<p>
(m × n) × (n × p) = (m × p)
</p>

<p>We want:</p>

<p>
X (7 × 5) × W<sub>Q</sub> (5 × d<sub>q</sub>) = Q (7 × d<sub>q</sub>)
</p>

<p>
So:
</p>

<p>
d<sub>model</sub> = 5
</p>

<p>
Therefore W<sub>Q</sub> rows must be 5.
</p>

<p>
So
</p>

<p>
W<sub>Q</sub> = (5 × d<sub>q</sub>)
</p>

<h2>5. Choosing Query Dimension d<sub>q</sub></h2>

<p>This is a design choice (hyperparameter).</p>

<p>We can choose:</p>

<ul>
<li>d<sub>q</sub> = 2</li>
<li>d<sub>q</sub> = 3</li>
<li>d<sub>q</sub> = 5</li>
<li>d<sub>q</sub> = 8</li>
</ul>

<p>Example:</p>

<p>
Choose d<sub>q</sub> = 3
</p>

<p>
Then
</p>

<p>
W<sub>Q</sub> = 5 × 3
</p>

<p>
So
</p>

<p>
Q = 7 × 3
</p>

<p>Meaning each word now has 3 query features.</p>

<h2>6. Why Reduce Dimension?</h2>

<p>Original embedding:</p>

<p>
5 features
</p>

<p>But attention comparison may only need a few important features.</p>

<table border="1">
<tr>
<th>Feature</th>
<th>Meaning</th>
</tr>

<tr>
<td>f1</td>
<td>noun</td>
</tr>

<tr>
<td>f2</td>
<td>verb</td>
</tr>

<tr>
<td>f3</td>
<td>action</td>
</tr>

<tr>
<td>f4</td>
<td>position</td>
</tr>

<tr>
<td>f5</td>
<td>grammar</td>
</tr>

</table>

<p>Attention might only need:</p>

<ul>
<li>action</li>
<li>object</li>
<li>subject</li>
</ul>

<p>So projection compresses features.</p>

<h2>7. Why Must d<sub>q</sub> = d<sub>k</sub> ?</h2>

<p>Attention score is computed using dot product.</p>

<p>
Score = Q · K<sup>T</sup>
</p>

<p>Dot product requires same dimension.</p>

<p>Example:</p>

<p>
Query = [0.5, 0.2, 0.8]<br>
Key = [0.1, 0.9, 0.4]
</p>

<p>Both are 3D vectors.</p>

<p>If dimensions differ:</p>

<p>
Query = 3<br>
Key = 4
</p>

<p>Dot product is impossible.</p>

<p>So we enforce</p>

<p>
d<sub>q</sub> = d<sub>k</sub>
</p>

<h2>8. Full Example</h2>

<p>Sentence:</p>

<p>
The clever fox jumped on lazy fox
</p>

<p>Tokens:</p>

<p>
n = 7
</p>

<p>Embedding size:</p>

<p>
d<sub>model</sub> = 5
</p>

<p>Input matrix:</p>

<p>
X = 7 × 5
</p>

<p>Choose</p>

<p>
d<sub>q</sub> = 3<br>
d<sub>k</sub> = 3<br>
d<sub>v</sub> = 4
</p>

<table border="1">
<tr>
<th>Matrix</th>
<th>Size</th>
</tr>

<tr>
<td>WQ</td>
<td>5 × 3</td>
</tr>

<tr>
<td>WK</td>
<td>5 × 3</td>
</tr>

<tr>
<td>WV</td>
<td>5 × 4</td>
</tr>

</table>

<h3>Compute</h3>

<p>
Q = XW<sub>Q</sub>
</p>

<p>
(7×5) × (5×3) = 7×3
</p>

<p>
K = XW<sub>K</sub>
</p>

<p>
(7×5) × (5×3) = 7×3
</p>

<p>
V = XW<sub>V</sub>
</p>

<p>
(7×5) × (5×4) = 7×4
</p>

<h2>9. Why Value Can Have Different Dimension?</h2>

<p>Because values are not used for similarity comparison.</p>

<p>Only Q and K compute attention score.</p>

<p>So constraint:</p>

<p>
d<sub>q</sub> = d<sub>k</sub>
</p>

<p>but</p>

<p>
d<sub>v</sub> can be anything
</p>

<h2>10. Intuition</h2>

<p>Think of a library search system.</p>

<ul>
<li>Query = what you search</li>
<li>Key = tags of each book</li>
<li>Value = book content</li>
</ul>

<p>Search compares</p>

<p>
Query vs Key
</p>

<p>But the returned information is</p>

<p>
Value
</p>

<h2>11. Summary</h2>

<p>If</p>

<p>
X ∈ R<sup>(n × d<sub>model</sub>)</sup>
</p>

<p>Then</p>

<p>
W<sub>Q</sub> ∈ R<sup>(d<sub>model</sub> × d<sub>q</sub>)</sup><br>
W<sub>K</sub> ∈ R<sup>(d<sub>model</sub> × d<sub>k</sub>)</sup><br>
W<sub>V</sub> ∈ R<sup>(d<sub>model</sub> × d<sub>v</sub>)</sup>
</p>

<p><b>Condition:</b></p>

<p>
d<sub>q</sub> = d<sub>k</sub>
</p>

<p>Because of dot product attention.</p>

