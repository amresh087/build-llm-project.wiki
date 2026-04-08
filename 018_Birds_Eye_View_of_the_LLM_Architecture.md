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