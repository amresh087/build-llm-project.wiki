## Overview

Layer Normalization is a core component of Transformer-based architectures such as GPT. It is used to stabilize and accelerate training by normalizing the outputs of neural network layers.

In GPT models, Layer Normalization appears multiple times inside Transformer blocks and also before the final output layer.


## Context: Where Layer Normalization Fits in GPT

### High-Level GPT Flow

1. Input Text → Tokenization
1. Token Embeddings + Positional Embeddings
1. Pass through Transformer Blocks
1. Output Layer → Predict Next Token

## Transformer Block Structure

* Each Transformer block contains:
* Layer Normalization
* Masked Multi-Head Attention
* Dropout
* Residual (Shortcut) Connections
* Feed Forward Neural Network
* Another Layer Normalization

👉 Layer Normalization is applied:

* Before attention
* After attention
* Before output layer


## Why Do We Need Layer Normalization?

Training deep neural networks can be unstable due to:

### 1. Vanishing Gradient Problem
* Gradients become too small
* Learning stops

### 2. Exploding Gradient Problem
* Gradients become too large
* Training becomes unstable

### 3. Internal Covariate Shift
* Input distribution to layers keeps changing during training
* Slows down convergence

## ✅ Benefits of Layer Normalization

Benefit    |    Explanation
--         |    --
Stable Training | Prevents exploding/vanishing gradients
Faster Convergence | Reduces internal covariate shift
Batch Independent | Works even with small batch sizes
Better for Transformers | Ideal for sequential models like GPT

## ⚙️ Core Idea of Layer Normalization

For each layer output:

1. Compute Mean (μ)
1. Compute Variance (σ²)
1. Normalize each value
📌 Formula
<img width="405" height="191" alt="Screenshot 2026-04-14 at 8 05 23 PM" src="https://github.com/user-attachments/assets/284d48c1-58ec-4f19-b26c-e14853aea68b" />

## 🔍 Example

Given outputs:

x = [1.1, 0.8, 2.3, 4.4]

Steps:

1. Compute mean = 2.15
1. Compute variance
1. Apply normalization
### 🎯 Result:
Mean ≈ 0
Variance ≈ 1

## 🧪 Batch-Level Behavior

For a batch:

* Each row is normalized independently
* Normalization is applied across features (columns)

Example:

Batch shape: (2, 5)

Output shape: (2, 6)

Each row:

* Mean → 0
* Variance → 1
