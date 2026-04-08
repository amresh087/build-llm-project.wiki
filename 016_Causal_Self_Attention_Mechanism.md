


Causal Self Attention Mechanism

<img width="1563" height="500" alt="Screenshot 2026-04-07 at 2 01 53 PM" src="https://github.com/user-attachments/assets/4dad76db-4955-4ad5-954e-15167fc0a464" />

## Problem with Standard Self-Attention

Self-attention allows:
👉 A token to see future tokens

Example:

"journey" can see "step"

❌ This is wrong for language generation
(you shouldn't know the future)

##  What is Causal Attention?
Definition

Causal Attention ensures:

👉 A token can only attend to:

Itself
Previous tokens
🔍 Example

Sentence:

your journey begins with one step

For token "journey":

✅ Can attend: your, journey
❌ Cannot attend: begins, with, step

## Causal Mask

We enforce this using a mask matrix

Lower Triangular Mask

`1   0   0   0   0   0`

`1   1   0   0   0   0`

`1   1   1   0   0   0`

`1   1   1   1   0   0`

...

👉 Everything above diagonal = masked mean zero

<img width="700" height="300" alt="Screenshot 2026-04-07 at 4 52 33 PM" src="https://github.com/user-attachments/assets/fcc2d95a-08d6-477c-8cf4-cb607a6d6c55" />


## Implementation Approaches

❌ Naive Approach (Not Recommended)

Compute softmax

Zero out future tokens

Renormalize

🚨 Problem: Data Leakage

Future tokens already influenced softmax

## Correct Approach (Used in GPT)

<img width="600" height="150" alt="Screenshot 2026-04-08 at 1 24 42 PM" src="https://github.com/user-attachments/assets/bcc3faba-9a57-415c-86ad-7614417924c4" />

Step 1: Apply Mask BEFORE Softmax

      Replace future positions with: −∞

Step 2: Apply Softmax

     softmax(−∞)=0

✅ Automatically:

Masks future tokens

Keeps row sum = 1

No leakage

## Final Pipeline (Causal Attention)
1. Compute Q, K, V
1. Compute scores 𝑄𝐾𝑇
1. Apply mask (set future → -∞)
1. Scale 
1. Softmax
1. Multiply with V

## Dropout in Attention

What is Dropout?

Randomly disables some weights during training

## Why?

Prevents overfitting

Avoids "lazy neurons"

Improves generalization

## Where Applied?

In transformers:

After attention weights ✅ (most common)

After output (optional)

## Example (50% dropout)


<img width="710" height="500" alt="Screenshot 2026-04-08 at 1 52 18 PM" src="https://github.com/user-attachments/assets/6dd6f35b-619a-4b1c-a03e-2a1dbe2b8eed" />

Randomly sets ~50% weights to 0

Remaining weights scaled up

**Dropout Algo is used in DL for underfinting and overfiting problem.**

<img width="500" height="200" alt="Screenshot 2026-04-08 at 2 22 05 PM" src="https://github.com/user-attachments/assets/c4e5322f-8a98-4e61-8394-f173a57a89d5" />

In the above diagram, a problem like underfitting or overfitting may occur. In neural networks, since there are multiple neurons, some neurons may become lazy and think that the task will be handled by other neurons.

This leads to co-dependency, where not all neurons learn properly.

To solve this, we use Dropout. Dropout randomly deactivates (turns off) some neurons during training. Because of this, all neurons are forced to learn and handle the task independently.

<img width="500" height="200" alt="Screenshot 2026-04-08 at 2 32 38 PM" src="https://github.com/user-attachments/assets/7077f6e3-fef3-491b-b0e8-bd5698ea2eec" />


As a result:
1. The model becomes more robust
1. Overfitting is reduced
1. Generalization improves

## Batch Processing

Instead of single sentence:

[6 x 3] → (tokens x embedding)

We use batches:

[batch_size x tokens x embedding]

## Example:

[2 x 6 x 3]

Output Shape

[2 x 6 x d_out]