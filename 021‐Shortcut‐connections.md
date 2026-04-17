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