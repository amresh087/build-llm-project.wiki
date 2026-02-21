<h1>Self-Attention Mechanism (Simplified)</h1>

<p><strong>Without Trainable Weights</strong><br>
Foundation for understanding Transformers and Large Language Models</p>

<hr>

<h2>1. Introduction</h2>
<p>
This document explains the <strong>Self-Attention mechanism</strong> from first principles.
The goal is to build intuition <strong>before</strong> introducing trainable parameters such as
<strong>Query, Key, and Value</strong>.
</p>

<p>Self-attention solves major problems of older models (RNNs/LSTMs):</p>
<ul>
  <li>Poor handling of long-range dependencies</li>
  <li>Sequential computation (slow)</li>
  <li>Loss of global context</li>
</ul>

<hr>

<h2>2. Objective</h2>
<p>By the end of this document, you will understand:</p>
<ul>
  <li>How attention scores are computed</li>
  <li>How attention weights are normalized</li>
  <li>How context vectors are generated</li>
  <li>Why matrix multiplication is critical</li>
  <li>Why trainable weights are necessary</li>
</ul>

<hr>

<h2>3. Example Sentence</h2>
<p>We use the sentence:</p>

<blockquote>
  <strong>Your journey starts with one step</strong>
</blockquote>

<ul>
  <li>Total tokens: <strong>6</strong></li>
  <li>Each token is converted into an <strong>embedding vector</strong></li>
  <li>For simplicity, embeddings are <strong>3-dimensional</strong></li>
</ul>

<hr>

<h2>4. Why Attention Is Needed</h2>
<p>
Embeddings capture <strong>meaning</strong>, but not <strong>context</strong>.
</p>

<p>
Example: The word <em>journey</em> alone does not indicate how strongly it relates
to <em>starts</em> or <em>step</em>.
</p>

<p>
Self-attention converts embeddings into <strong>context-aware representations</strong>.
</p>

<hr>

<h2>5. Notation</h2>
<ul>
  <li><code>X = [X₁, X₂, ..., Xₙ]</code> → Input embeddings</li>
  <li><code>Z = [Z₁, Z₂, ..., Zₙ]</code> → Context vectors</li>
</ul>

<p>
Where:<br>
<code>Xᵢ</code> = embedding of token <em>i</em><br>
<code>Zᵢ</code> = context-aware vector of token <em>i</em>
</p>

<hr>

<h2>6. Query Concept</h2>
<p>Self-attention works by:</p>
<ul>
  <li>Choosing one token as the <strong>query</strong></li>
  <li>Comparing it with <strong>all tokens</strong></li>
</ul>

<p>
Example:<br>
Query token: <strong>journey</strong><br>
Query vector: <code>X₂</code><br>
Output: context vector <code>Z₂</code>
</p>

<hr>

<h2>7. Attention Scores</h2>
<p>
Attention score is computed using the <strong>dot product</strong>.
</p>

<div class="formula">
Xᵢ · Xⱼ = |Xᵢ||Xⱼ|cos(θ)
</div>

<p>
High value → vectors are aligned<br>
Low value → vectors are unrelated
</p>

<div class="formula">
score(2, i) = X₂ · Xᵢ
</div>

<hr>

<h2>8. Attention Weights (Softmax)</h2>
<p>
Raw scores are normalized using <strong>Softmax</strong>.
</p>

<div class="formula">
softmax(xᵢ) = exp(xᵢ) / Σ exp(xⱼ)
</div>

<ul>
  <li>Values between 0 and 1</li>
  <li>Sum of weights = 1</li>
  <li>Higher scores get more attention</li>
</ul>

<hr>

<h2>9. Context Vector (Single Token)</h2>
<p>
The context vector is a <strong>weighted sum</strong> of embeddings.
</p>

<div class="formula">
Z₂ = Σ α₂ᵢ · Xᵢ
</div>

<hr>

<h2>10. Context Vectors for All Tokens</h2>
<ul>
  <li>Each token acts as a query once</li>
  <li>Each token attends to all others</li>
  <li>Total context vectors = number of tokens</li>
</ul>

<hr>

<h2>11. Attention Weight Matrix</h2>
<ul>
  <li>Shape: <code>n × n</code></li>
  <li>Rows → query tokens</li>
  <li>Columns → key tokens</li>
  <li>Each row sums to <strong>1</strong></li>
</ul>

<hr>

<h2>12. Efficient Computation (Matrix Form)</h2>
<div class="formula">
AttentionScores = X · Xᵀ
</div>

<hr>

<h2>13. Attention Weights Matrix</h2>
<div class="formula">
AttentionWeights = softmax(AttentionScores)
</div>

<hr>

<h2>14. Computing Context Vectors</h2>
<div class="formula">
Z = AttentionWeights · X
</div>

<p>
Each row of <code>Z</code> is a context vector.
</p>

<hr>

<h2>15. Complete Self-Attention Pipeline</h2>
<ol>
  <li>Compute attention scores</li>
  <li>Apply softmax normalization</li>
  <li>Compute context vectors</li>
</ol>

<hr>

<h2>16. Limitation of This Approach</h2>
<blockquote>
The cat sat on the mat because it is warm.
</blockquote>

<p>
The word <em>warm</em> should attend strongly to <em>mat</em>, even if embeddings are not similar.
</p>

<hr>

<h2>17. Why Trainable Weights Are Needed</h2>
<ul>
  <li>Learn contextual importance</li>
  <li>Capture long-range dependencies</li>
  <li>Go beyond semantic similarity</li>
</ul>

<p>
This leads to Query–Key–Value, causal attention, and multi-head attention.
</p>

<hr>

<h2>18. Summary</h2>
<ul>
  <li>Self-attention creates context-aware embeddings</li>
  <li>Dot products measure relevance</li>
  <li>Softmax produces attention weights</li>
  <li>Matrix multiplication ensures efficiency</li>
  <li>Trainable weights are essential for real LLMs</li>
</ul>

<footer>
  <p>Self-Attention – Simplified Explanation</p>
</footer>
