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