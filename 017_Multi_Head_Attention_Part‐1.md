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

## Example: 2 Heads

Each head produces:

(6, 2)

After concatenation:

(6, 4)

👉 Formula:

Final dimension = d_out × number_of_heads


<h2 data-section-id="1yh3zg2" data-start="2386" data-end="2405">Visualization</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Component | Single Head | Multi-Head (2 heads)
-- | -- | --
Q, K, V | 1 set | 2 sets
Context | (6,2) | (6,2) + (6,2)
Output | (6,2) | (6,4)

</div></div>
