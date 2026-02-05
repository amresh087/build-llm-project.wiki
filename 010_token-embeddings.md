
<img width="782" height="475" alt="Screenshot 2026-02-05 at 6 04 47 PM" src="https://github.com/user-attachments/assets/c16fbc7d-4678-4973-9f8b-d0933bc49a64" />

## What Token Embeddings Are

Token embeddings are vector representations of tokens (words or subwords).

They map discrete tokens into continuous vectors that a model can work with mathematically.

Embeddings capture semantic similarity — similar tokens have similar vectors.

## Why Embeddings Are Needed

Neural networks require numerical input.

Raw text can’t be fed directly into a model.

Embeddings allow models to learn relationships between tokens during training.

## How Embeddings Work in LLMs

Each token is assigned a position in an embedding matrix.

The model looks up the vector for each token.

These vectors are then combined with other layers, such as positional encodings, to feed into transformer blocks.

## Key Concepts Often Covered

Embedding Matrix – a learned parameter of shape vocab_size × embedding_dim

Training – embeddings are learned jointly with model parameters

Semantic Structure – embeddings position similar tokens closely in vector space
