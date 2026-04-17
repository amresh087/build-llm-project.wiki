## 1. Overview

Shortcut connections (also called skip connections or residual connections) are a key architectural component in deep neural networks, especially in Transformer models like GPT.

They allow information and gradients to flow more easily across layers by creating an alternate path that bypasses one or more layers.

## 2. Where Shortcut Connections Appear in Transformers

In a Transformer block, shortcut connections appear at two main places:

* After Multi-Head Attention
* After Feed Forward Network (FFN)

They are represented by the “+” symbols in architecture diagrams:

        Input → LayerNorm → Attention → + (skip connection)
                             ↓
                         Output

        Input → LayerNorm → FFN → + (skip connection)
                             ↓
                         Output

## 3. Why Shortcut Connections Are Needed
### 3.1 Vanishing Gradient Problem

In deep neural networks:

* Gradients shrink as they move backward through layers
* Earlier layers receive extremely small gradients
* Weight updates become negligible
* Training becomes slow or stops

Result:

The model fails to learn effectively in deep architectures.

## 4. Intuition of Vanishing Gradients

During backpropagation:

* Gradient flows from output → input
* Each layer multiplies gradients
* Small values multiply repeatedly → become even smaller

Example:

      0.5 → 0.0013 → 0.0007 → 0.00001

Eventually:

* Gradient ≈ 0
* Weight updates stop
* Learning stagnates