<h1>Self-Attention with Trainable Weights</h1>
<h2>It is also known as Scaled Dot-Product Attention — Complete Unified Guide</h2>

<hr>

<h2>1. Introduction</h2>
<p>
Self-attention is the core building block behind modern Transformer-based Large Language Models (LLMs) such as GPT.
</p>
<p>
This document explains self-attention with trainable weights, also called Scaled Dot-Product Attention. It combines
mathematical foundations, intuition, and step-by-step explanation.
</p>

<ul>
    <li>Why Query, Key, Value (QKV) exist</li>
    <li>How attention scores are computed</li>
    <li>Why scaling by √d is required</li>
    <li>How context vectors are formed</li>
</ul>

<hr>

<h2>2. Recap: Self-Attention Without Trainable Weights</h2>

<p><strong>Example Sentence:</strong></p>
<pre>
your journey starts with one step
</pre>

<p>
Previously, each token was represented by a fixed embedding vector.
</p>

<h3>What We Did</h3>
<ol>
    <li>Computed similarity using dot products</li>
    <li>Normalized scores into attention weights</li>
    <li>Computed context vectors using weighted sums</li>
</ol>

<h3>Limitation</h3>
<ul>
    <li>No learning</li>
    <li>No trainable parameters</li>
    <li>Fixed attention behavior</li>
</ul>

<hr>

<h2>3. Goal of This Lecture</h2>
<p>
Compute a context vector for each token using trainable weights so the model can learn relationships between tokens.
</p>

<hr>

<h2>4. Why Context Vectors Matter</h2>

<table border="1">
    <tr>
        <th>Vector Type</th>
        <th>Contains</th>
    </tr>
    <tr>
        <td>Embedding Vector</td>
        <td>Token meaning only</td>
    </tr>
    <tr>
        <td>Context Vector</td>
        <td>Meaning + relationships with other tokens</td>
    </tr>
</table>

<hr>

<h2>5. Query, Key, and Value (QKV)</h2>

<table border="1">
    <tr>
        <th>Component</th>
        <th>Purpose</th>
    </tr>
    <tr>
        <td>Query (Q)</td>
        <td>What the token is looking for</td>
    </tr>
    <tr>
        <td>Key (K)</td>
        <td>What the token offers</td>
    </tr>
    <tr>
        <td>Value (V)</td>
        <td>Information to be aggregated</td>
    </tr>
</table>

<hr>



<h2>6. Step 1: Input Embeddings</h2>

<p>
Assume 6 tokens, each with embedding dimension 3.
</p>

<pre>
X ∈ ℝ^(6 × 3)
</pre>

<p>Tokens:</p>
<pre>
your | journey | starts | with | one | step
</pre>

<hr>

<h2>7. Step 2: Trainable Weight Matrices</h2>

<table border="1">
    <tr>
        <th>Matrix</th>
        <th>Shape</th>
    </tr>
    <tr>
        <td>WQ</td>
        <td>3 × 2</td>
    </tr>
    <tr>
        <td>WK</td>
        <td>3 × 2</td>
    </tr>
    <tr>
        <td>WV</td>
        <td>3 × 2</td>
    </tr>
</table>

<p>
These matrices are learned during training.
</p>
we know matrix multipilcation 

(m × n) × (n × p) = (m × p)

mean n we can take 2 or 3 or 4, 5 ...... becuase while we are trained model by using Trainable then may be not for all 

Original embedding:

3 features

But attention comparison may only need a few important features


Feature |   Meaning
--      |   --
f1 | noun
f2 | verb
f3 | action


<p>Attention might only need:</p>
<ul>
<li>action</li>
<li>object</li>
<li>subject</li>
</ul>

<hr>

<h2>8. Step 3: Compute Queries, Keys, Values</h2>

=> Input X Wq
=> (6X3) X (3 X 2)=Query=6X2

=> Input X Wk
=> (6X3) X (3 X 2)=Keys=6X2


=> Input X Wv
=> (6X3) X (3 X 2)=Values=6X2



<pre>
Q = X · WQ   → (6 × 2)
K = X · WK   → (6 × 2)
V = X · WV   → (6 × 2)
</pre>

<p>
Each token now has a query, key, and value vector.
</p>

<img width="713" height="450" alt="Screenshot 2026-03-08 at 2 24 12 PM" src="https://github.com/user-attachments/assets/489dde07-368e-4989-a66f-6eb4db140e4d" />

Here, we have place some random values in the K, Q, V matrix. While we will trained the model then replace the actual value


<hr>

<h2>9. Step 4: Attention Scores</h2>

<img width="713" height="450" alt="Screenshot 2026-04-05 at 9 07 49 PM" src="https://github.com/user-attachments/assets/866e1e7d-7c49-4e9a-a62f-6bd120c6d708" />
<p>
Attention scores measure how strongly a query matches each key.
</p>

<pre>
AttentionScores = Q · Kᵀ
</pre>

<pre>
(6 × 2) · (2 × 6) → (6 × 6)
</pre>

<hr>

<h2>10. Step 5: Scaling the Scores</h2>

<img width="713" height="450" alt="Screenshot 2026-04-05 at 9 30 12 PM" src="https://github.com/user-attachments/assets/9f064299-7d54-4ba2-8aaa-87af4b0bcb7a" />

<pre>
ScaledScores = (Q · Kᵀ) / √dₖ
</pre>

<p>
Scaling is required to:
</p>

<ul>
    <li>Prevent softmax saturation</li>
    <li>Control variance growth</li>
    <li>Stabilize gradients</li>
</ul>

<hr>

<h2>11. Step 6: Attention Weights</h2>

<pre>
AttentionWeights = softmax(ScaledScores)
</pre>

<p>
Properties:
</p>

<ul>
    <li>Values between 0 and 1</li>
    <li>Each row sums to 1</li>
    <li>Interpretable as probabilities</li>
</ul>

<hr>

<h2>12. Step 7: Context Vectors</h2>

<img width="713" height="450" alt="Screenshot 2026-04-05 at 9 33 11 PM" src="https://github.com/user-attachments/assets/7d5d8319-5e77-46d5-9e42-022d42e6e154" />


<pre>
Context = AttentionWeights · V
</pre>

<pre>
(6 × 6) · (6 × 2) → (6 × 2)
</pre>

<p>
Each row is the final context vector for one token.
</p>

<hr>

<h2>13. Complete Attention Pipeline</h2>

<pre>
Input Embeddings
    ↓
Linear Projections (WQ, WK, WV)
    ↓
Queries, Keys, Values
    ↓
Dot Product (Q · Kᵀ)
    ↓
Scale by √dₖ
    ↓
Softmax
    ↓
Attention Weights
    ↓
Weighted Sum with V
    ↓
Context Vectors
</pre>

<hr>

<h2>14. Query–Key–Value Analogy</h2>

<table border="1">
    <tr>
        <th>Component</th>
        <th>Analogy</th>
    </tr>
    <tr>
        <td>Query</td>
        <td>Search request</td>
    </tr>
    <tr>
        <td>Key</td>
        <td>Index or label</td>
    </tr>
    <tr>
        <td>Value</td>
        <td>Actual content</td>
    </tr>
</table>

<hr>

<h2>15. What Comes Next</h2>

<ul>
    <li>Causal (Masked) Attention</li>
    <li>Multi-Head Attention</li>
</ul>

<hr>

<h2>16. Final Takeaway</h2>

<p>
Attention is the heart of Transformers. Everything reduces to matrix multiplication,
dot products, and softmax.
</p>

<p>
If you understand this document, you understand the core of GPT-style models.
</p>
