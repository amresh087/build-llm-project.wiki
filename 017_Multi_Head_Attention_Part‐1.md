
<img width="696" height="417" alt="Screenshot 2026-04-08 at 11 26 26 PM" src="https://github.com/user-attachments/assets/90e8df9b-c3ea-4b57-99e4-495c34b4d421" />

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

Component   |   Single Head   |   Multi-Head (2 heads)
--          |       --        |     --
Q, K, V     |    1 set        |    2 sets
Context     |    (6,2)        |   (6,2) + (6,2)
Output      |    (6,2)        |    (6,4)


## Concatenation

Final output is formed by:

Final Context = concat(head1, head2, ..., headN)

Concatenation is done along last dimension

Number of rows stays same



mean Concatenation is not addtion it is touching


**Addition**

<img width="445" height="215" alt="Screenshot 2026-04-08 at 11 36 50 PM" src="https://github.com/user-attachments/assets/d999b9fc-809f-42aa-bfde-16a5e3bb9d2c" />

**Concatenation**


<img width="489" height="390" alt="Screenshot 2026-04-08 at 11 38 22 PM" src="https://github.com/user-attachments/assets/5d12639f-83d6-4f54-b073-22c2699f17f0" />




## Implementation Idea

Step 1: Create multiple attention heads

`for each head:`
    `output = CausalAttention(x)`

Step 2: Concatenate outputs

`final_output = torch.cat([head(x) for head in heads], dim=-1)`

## Multi-Head Wrapper Class (Concept)

Inputs:

d_in → input dimension

d_out → output per head

num_heads → number of heads

**Output Shape:**

(batch_size, tokens, d_out × num_heads)

##vExample

Given:

`batch_size = 2`
`tokens = 6`
`d_out = 2`
`heads = 2`

Output:

(2, 6, 4)

## Limitation of This Approach

Heads are computed sequentially

Inefficient for large models

## Real-World Optimization

Modern LLMs (like GPT) use:

Parallel computation

Weight splitting technique

👉 Covered in next lecture


