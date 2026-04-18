## 1. Token Embeddings

### Each token → vector of size 768

Total:

       vocab_size × emb_dim= 50257 × 768 ≈ 38.6M

## 2. Positional Embeddings

### Each position (0–1023) has its own embedding

     context_length × emb_dim= 1024 × 768 ≈ 0.8M


## 3. Transformer Layers (12 layers)

### Each layer has 2 big parts:

### 🔹 (A) Multi-Head Attention

Weights for:

* Q, K, V projections
* Output projection

Total in multihead attension approx:

         4 × (emb_dim × emb_dim)
       = 4 × (768 × 768)
       ≈ 2.36M per layer

### 🔹 (B) Feed Forward Network

Two linear layers:
      
      a. emb_dim → 4*emb_dim
       =768 → 3072

      b. 4*emb_dim → emb_dim
       3072 → 768


       total in Feed Forward  = a+b
       = (768 × 3072) + (3072 × 768)
       ≈ 4.7M per layer

Total per layer:

        ≈ 2.36M + 4.7M ≈ 7.1M

For 12 layers:

        12 × 7.1M ≈ 85M


Final Total

Component | Params
  --      |   --
Token embeddings | ~38.6M
Positional embeddings | ~0.8M
Transformer layers | ~85M
Total | ~124M




