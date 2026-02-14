
<img width="700" height="311" alt="Screenshot 2026-02-14 at 11 21 09 AM" src="https://github.com/user-attachments/assets/670ba90e-b25f-42c3-a8ec-9b7f62607018" />

<img width="700" height="222" alt="Screenshot 2026-02-14 at 11 23 03 AM" src="https://github.com/user-attachments/assets/462206c0-7001-4c1f-b747-e89fca169c6c" />



📌 Overview

This lecture explains Positional Encoding, a critical concept in Large Language Models (LLMs).
It focuses on why positional information is required, different types of positional embeddings, and how to implement them in practice.

🎯 Learning Objectives

* By the end of this lecture, you will be able to:

* Understand why token embeddings alone are insufficient

* Explain absolute vs relative positional embeddings

* Implement learned positional embeddings

* Understand embedding dimensions and shapes

* Prepare final input embeddings for Transformer models



🧠 Recap: Token Embeddings
1. Tokenization

Input text is split into tokens

Token ≠ word (subword tokenization is common)

2. Vocabulary & Token IDs

Each token maps to a unique token ID

Example: GPT models have ~50k tokens

3. Token Embeddings

Token IDs are converted to dense vectors

Purpose:

Capture semantic meaning

Preserve relationships between words