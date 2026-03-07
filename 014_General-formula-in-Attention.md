

<h1>Understanding Query, Key, Value Matrix Dimensions</h1>

<h2>1. Input Matrix</h2>

<p>Suppose we have the sentence:</p>

<p><b>The clever fox jumped on lazy fox</b></p>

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

<p>Number of tokens:</p>

<p>n = 7</p>

<p>Assume embedding dimension:</p>

<p>d_model = 5</p>

<p>So the input matrix is:</p>

<p>X ∈ ℝ^(7 × 5)</p>

<p>This means:</p>

<ul>
<li>7 rows → tokens</li>
<li>5 columns → embedding features</li>
</ul>

<hr>

<h2>2. Input Matrix Representation</h2>

<table border="1">
<tr>
<th>Token</th>
<th>f1</th>
<th>f2</th>
<th>f3</th>
<th>f4</th>
<th>f5</th>
</tr>

<tr><td>The</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>clever</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>fox</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>jumped</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>on</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>lazy</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td>fox</td><td></td><td></td><td></td><td></td><td></td></tr>
</table>

<hr>

<h2>3. Why Query, Key, Value Are Needed</h2>

<p>Self-attention allows each word to find which other words are important.</p>

<ul>
<li>Query → what the word is searching for</li>
<li>Key → what information each word contains</li>
<li>Value → information passed to the output</li>
</ul>

<hr>

<h2>4. Linear Projection</h2>

<p>Queries, Keys and Values are computed using matrix multiplication.</p>

<p>Q = X × WQ</p>
<p>K = X × WK</p>
<p>V = X × WV</p>

<hr>

<h2>5. Matrix Multiplication Rule</h2>

<p>(m × n) × (n × p) = (m × p)</p>

<p>Since:</p>

<p>X = (7 × 5)</p>

<p>Then WQ must start with 5 rows.</p>

<p>So:</p>

<p>WQ = (5 × d_q)</p>

<hr>

<h2>6. Choosing Query Dimension</h2>

<p>The query dimension is a design choice (hyperparameter).</p>

<p>Example:</p>

<p>d_q = 3</p>

<p>Then:</p>

<p>WQ = (5 × 3)</p>

<p>Now compute Query:</p>

<p>Q = X × WQ</p>

<p>(7 × 5) × (5 × 3) = (7 × 3)</p>

<p>So every token now has a 3-dimension Query vector.</p>

<hr>

<h2>7. Key Matrix</h2>

<p>K = X × WK</p>

<p>If:</p>

<p>WK = (5 × 3)</p>

<p>Then:</p>

<p>K = (7 × 3)</p>

<hr>

<h2>8. Value Matrix</h2>

<p>V = X × WV</p>

<p>If:</p>

<p>WV = (5 × 4)</p>

<p>Then:</p>

<p>V = (7 × 4)</p>

<hr>

<h2>9. Why dq = dk</h2>

<p>Attention score is computed using dot product:</p>

<p>Score = Q × Kᵀ</p>

<p>Dot product requires vectors of the same dimension.</p>

<p>Example:</p>

<p>Query = [0.5, 0.2, 0.8]</p>

<p>Key = [0.1, 0.9, 0.4]</p>

<p>Both vectors are 3-dimensional.</p>

<p>So:</p>

<p>d_q = d_k</p>

<hr>

<h2>10. Summary</h2>

<p>If:</p>

<p>X ∈ ℝ^(n × d_model)</p>

<p>Then:</p>

<p>WQ ∈ ℝ^(d_model × d_q)</p>
<p>WK ∈ ℝ^(d_model × d_k)</p>
<p>WV ∈ ℝ^(d_model × d_v)</p>

<p>Condition:</p>

<p>d_q = d_k</p>

<p>This is required because attention uses dot product between Query and Key.</p>
