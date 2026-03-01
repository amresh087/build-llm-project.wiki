<h1>Simplified-Self-Attention Mechanism</h1>
<h2>Complete Documentation (Simplified Version Without Trainable Weights)</h2>

<h2>1. Introduction and Motivation</h2>
<p>
This lecture is part of the <b>“Build Large Language Models from Scratch”</b> series.
Until now, the series focused on data preparation, tokenization, and sampling.
This lecture introduces the most important concept behind modern LLMs: <b>Attention</b>.
</p>

<h3>Why Attention Was Needed</h3>
<ul>
    <li>Long-range dependencies</li>
    <li>Forgetting earlier context</li>
    <li>Sequential (slow) computation</li>
</ul>

<p>Attention was introduced to:</p>
<ul>
    <li>Allow models to look at all tokens at once</li>
    <li>Decide which words matter more</li>
    <li>Create context-aware representations</li>
</ul>

<h2>2. Goal of This Lecture</h2>
<ul>
    <li>Build self-attention from scratch</li>
    <li>Use pure mathematics and Python</li>
    <li>Avoid trainable weights intentionally</li>
    <li>Focus only on intuition and understanding</li>
</ul>

<p>This lecture is the foundation for:</p>
<ul>
    <li>Trainable self-attention</li>
    <li>Query–Key–Value (QKV)</li>
    <li>Causal (masked) attention</li>
    <li>Multi-head attention</li>
</ul>

<h2>3. Example Sentence and Embeddings</h2>
<p><b>Sentence:</b> “Your journey starts with one step”</p>

<h3>Processing Steps in an LLM</h3>
<ol>
    <li>Text is tokenized</li>
    <li>Tokens are converted to IDs</li>
    <li>IDs are mapped to embedding vectors</li>
</ol>

<p>
In real LLMs, embeddings are 500–1000+ dimensions.<br>
In this lecture, we use <b>3-dimensional embeddings</b> for clarity.
</p>

<img width="600" height="500" alt="Screenshot 2026-02-21 at 10 50 50 AM" src="https://github.com/user-attachments/assets/dd4a1108-058c-42ef-9310-faa5ba8d184d" />

<img width="703" height="278" alt="Screenshot 2026-02-21 at 5 32 11 PM" src="https://github.com/user-attachments/assets/b13054c6-29b1-4495-87c3-dfeaf68e21a7" />

<div class="note">
<b>Mathematically :</b><br>
<ul>
    <li>If two vector line are pallel or angle more close then mean both are similar</li>
    <li>Dot Product vector</li>
</ul>


</div>

<div class="note">
<b>Important Limitation:</b><br>
Embeddings capture semantic meaning but do not capture context.
</div>


<h2>4. What Self-Attention Does</h2>
<p>
Self-attention converts input embeddings (X) into context vectors (Z).
</p>

<h2>5. Notation Used</h2>

<p><b>Input embeddings:</b></p>
<div class="formula">
X = {X₁, X₂, X₃, ..., Xₙ}
</div>

<p><b>Context vectors:</b></p>
<div class="formula">
Z = {Z₁, Z₂, Z₃, ..., Zₙ}
</div>

<p>
Example:<br>
X₂ → embedding for <b>journey</b><br>
Z₂ → context vector for <b>journey</b>
</p>

<h2>6. Query Concept (Single Token Focus)</h2>
<p>
One token is chosen as the query.<br>
Example query: <b>journey</b>
</p>

<p>
Goal: Convert X₂ into Z₂ by understanding how much it should attend to every token.
</p>

<h2>7. Measuring Importance Using Dot Product</h2>

<p><b>Key Question:</b></p>
<p>
“How relevant is token Xᵢ to query token X₂?”
</p>

<p><b>Dot Product Formula:</b></p>
<div class="formula">
Xᵢ · Xⱼ = |Xᵢ| |Xⱼ| cos(θ)
</div>

<p><b>Attention Score:</b></p>
<div class="formula">
Scoreᵢ = X₂ · Xᵢ
</div>

<ul>
    <li>Large score → strong relevance</li>
    <li>Small score → weak relevance</li>
</ul>

<img width="217" height="84" alt="Screenshot 2026-02-21 at 7 18 02 PM" src="https://github.com/user-attachments/assets/1ac66ad7-e53b-4d6c-ab9c-c5b4c807c164" />

<img width="223" height="50" alt="Screenshot 2026-02-21 at 7 18 28 PM" src="https://github.com/user-attachments/assets/9eeaf91e-70a9-4902-931b-3234d84b05e4" />

<img width="641" height="271" alt="Screenshot 2026-02-21 at 7 18 44 PM" src="https://github.com/user-attachments/assets/4b494fb5-e30c-4c21-9cfd-90787b58a4be" />

https://www.geeksforgeeks.org/maths/dot-product/


<h2>8. From Attention Scores to Attention Weights</h2>
<p>
Raw scores are not normalized and are hard to interpret.
</p>

<p>We want:</p>
<ul>
    <li>Values between 0 and 1</li>
    <li>All values to sum to 1</li>
</ul>

<h2>9. Why Softmax Is Used</h2>

<p><b>Softmax Formula:</b></p>
<div class="formula">
softmax(xᵢ) = eˣᵢ / Σⱼ eˣⱼ
</div>

<ul>
    <li>Amplifies large values</li>
    <li>Suppresses small values</li>
    <li>Outputs probabilities</li>
</ul>

<img width="662" height="349" alt="Screenshot 2026-02-22 at 3 27 37 PM" src="https://github.com/user-attachments/assets/c6d80916-cfe5-4d6d-9083-6ee773c9345a" />

we can implement our softmax but pytorch is provided its self like below

<img width="662" height="349" alt="Screenshot 2026-02-22 at 3 27 37 PM" src="https://github.com/user-attachments/assets/8216d7d0-07da-43f5-a80a-07e315db78a1" />



<h2>10. Computing a Single Context Vector</h2>

<img width="468" height="397" alt="Screenshot 2026-02-22 at 4 31 13 PM" src="https://github.com/user-attachments/assets/977b528c-7ea2-4089-a7f5-91da5c9d929d" />


<div class="formula">
Z₂ = Σᵢ₌₁ⁿ α₂,ᵢ · Xᵢ
</div>

<img width="651" height="296" alt="Screenshot 2026-02-22 at 4 39 58 PM" src="https://github.com/user-attachments/assets/9176cf41-3f8e-412e-85e1-7e9162e685e2" />

<img width="582" height="335" alt="Screenshot 2026-02-22 at 4 47 52 PM" src="https://github.com/user-attachments/assets/d80ca1b7-914e-4135-9bd0-63df3fdf1473" />

<img width="423" height="173" alt="Screenshot 2026-02-22 at 4 49 13 PM" src="https://github.com/user-attachments/assets/a2fb6713-818c-435e-b856-16e90584b395" />


<p>
The context vector is a weighted sum of all embeddings.
</p>

<h2>11. Context Vectors for All Tokens</h2>
<p>
Each token becomes a query once, and every token attends to every other token.
</p>

<h2>12. Attention Weight Matrix</h2>
<p>
Shape: <b>6 × 6</b><br>
Rows → queries<br>
Columns → keys
</p>

<h2>13. Efficient Computation Using Matrix Multiplication</h2>

<div class="formula">

Here we are using input vector 3 dimension

AttentionScores = X · Xᵀ
</div>

<p>
X: 6 × 3<br>
Xᵀ: 3 × 6<br>
Output: 6 × 6
</p>

<h2>14. Applying Softmax Row-Wise</h2>

<div class="formula">
AttentionWeights = softmax(AttentionScores)
</div>

<h2>15. Computing All Context Vectors</h2>

<div class="formula">
Z = AttentionWeights · X
</div>

<p>
Z has shape 6 × 3, where each row is a context vector.
</p>

<img width="500" height="300" alt="Screenshot 2026-03-01 at 11 24 48 AM" src="https://github.com/user-attachments/assets/b8f650d0-3689-45dd-9c54-5e6fa405bd53" />

Input vector is 3 dinmension hence 6X3


<h2>16. Complete Self-Attention Pipeline</h2>
<ol>
    <li>Compute attention scores: X · Xᵀ</li>
    <li>Normalize using softmax</li>
    <li>Compute context vectors: AttentionWeights · X</li>
</ol>

<h2>17. Limitation of This Simplified Attention</h2>
<p>
This version depends purely on semantic similarity.
</p>

<h2>18. Why Trainable Weights Are Needed</h2>
<ul>
    <li>Learn contextual importance</li>
    <li>Capture relationships, not just similarity</li>
    <li>Handle long-range dependencies</li>
</ul>

<h2>19. Final Takeaways</h2>
<ul>
    <li>Self-attention creates context-aware embeddings</li>
    <li>Dot product measures relevance</li>
    <li>Softmax produces probabilities</li>
    <li>Matrix multiplication enables efficiency</li>
    <li>Trainable weights are essential for real LLMs</li>
</ul>

