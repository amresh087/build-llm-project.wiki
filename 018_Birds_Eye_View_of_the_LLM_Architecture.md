 
<img width="1038" height="432" alt="Screenshot 2026-04-09 at 12 46 43 AM" src="https://github.com/user-attachments/assets/63a67d30-6618-47d1-b40a-8dd64613dd5f" />


<img width="626" height="521" alt="Screenshot 2026-04-09 at 12 56 19 AM" src="https://github.com/user-attachments/assets/cf763ad3-7c87-48de-9670-4d202b8e07cc" />


Research Paper

https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf



Introduction to LLM Architecture (GPT)

👉 Bird’s-eye view of how everything connects

## Big Picture: LLM Pipeline

             
          Input Text

               ↓

          Tokenization

               ↓

             Token IDs

                 ↓

    Token Embeddings + Positional Embeddings

                 ↓

      Transformer Blocks (Core)

                ↓

        Output Layer (Logits)

                ↓

       Next Word Prediction


## Key Concept: Context Vectors

Embeddings = meaning of word

Context vectors = meaning + relationship with other words

👉 Generated using Multi-Head Attention

🔥 Transformer Block (Most Important)

The Transformer Block is the core building unit of LLM.

## Components Inside Transformer Block:

1. Layer Normalization
1. Masked Multi-Head Attention
1. Dropout
1. Shortcut (Residual) Connections
1. Feed Forward Neural Network (FFN)
1. GELU Activation
1. Another Layer Norm




<img width="712" height="693" alt="Screenshot 2026-04-09 at 1 13 35 AM" src="https://github.com/user-attachments/assets/77bae752-325c-44c7-b891-8573b0feedfc" />


## GPT-2 Configuration

Parameter |     Value
--        |     --
Vocabulary Size | 50,257
Context Length | 1024 tokens
Embedding Size | 768
Number of Heads | 12
Number of Layers | 12
Parameters | ~124 Million

## Model Architecture (Simplified)


        Input Tokens

              ↓

          Embedding Layer

                ↓

         Positional Encoding

                ↓

              Dropout

                 ↓

      [ Transformer Block × 12 ]

                 ↓

          Final LayerNorm

               ↓

      Linear Layer (Output Head)

               ↓

      Logits (Vocabulary Size)


## What Are Logits?

Raw output values (not probabilities yet)

Later converted using Softmax

logits → softmax → probabilities

## Key Insight

👉 For each token, model predicts:

“What is the next word

## Embedding Layer Details

Token Embedding Matrix:

Shape: (vocab_size × embedding_dim)

Example: (50,257 × 768)

👉 Acts as lookup table

Positional Embedding Matrix:

Shape: (context_length × embedding_dim)

Example: (1024 × 768)

## Forward Pass (Simplified)

            Token IDs

                ↓

      Token Embedding Lookup

               ↓

      Add Positional Embedding

              ↓

          Dropout

             ↓

       Transformer Blocks

             ↓

        LayerNorm

            ↓

       Linear Layer

            ↓

         Logits


## Training Insight

All weights initialized randomly

Learned using backpropagation

Optimized during pre-training


## Why Attention is Core?

Without attention:

Model becomes like old models (RNN, LSTM)

With attention:

Understands relationships between all words

👉 That’s why:

“Attention is the heart of Transformers”

## GPT Model Sizes

Model | Layers | Embedding | Parameters
--    |   --   |    --     |  --
Small | 12 | 768 | 124M
Medium | 24 | 1024 | 355M
Large | 36 | 1280 | 774M
Extra Large | 48 | 1600 | 1.5B


<img width="512" height="400" alt="Screenshot 2026-04-14 at 2 55 27 PM" src="https://github.com/user-attachments/assets/e6916873-53b6-4504-ace8-4fb12336fc9a" />

In this diagram there are some input layer and some output layer, and some hidden layer


## What is Gradient?

In simple terms:

**Gradient = direction + speed to reduce error**

It tells the model:

“Which way should I change weights to get better results?”

## Real-life analogy

Imagine you're on a mountain 🌄:

You want to reach bottom (minimum error)

Gradient tells you:

go left ⬅️

go right ➡️

go down ⬇️ faster or slower




