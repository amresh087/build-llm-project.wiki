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

## Flow Inside Transformer Block

        Input Embeddings

              ↓

          LayerNorm

             ↓

       Multi-Head Attention

               ↓

       Add (Residual Connection)

              ↓

         LayerNorm

             ↓

    Feed Forward Network (GELU)

             ↓

     Add (Residual Connection)

              ↓

           Output