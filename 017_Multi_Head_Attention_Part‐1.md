## What is Multi-Head Attention?
💡 Core Idea

Instead of one attention mechanism, we use multiple attention heads.

👉 Each head:

Has its own Q, K, V matrices
Learns different relationships

## Why Multi-Head?

Single head:

Learns one type of relationship

Multi-head:

Learns multiple patterns:
1. Syntax
1. Semantics
1. Position relationships
1. Long/short dependencies

## Multi-Head Attention (Concept)

🔁 For each head:

Compute Q, K, V

Compute attention

Get context vector