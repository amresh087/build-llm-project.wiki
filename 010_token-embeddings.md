
<img width="790" height="400" alt="Screenshot 2026-02-05 at 6 04 47 PM" src="https://github.com/user-attachments/assets/c16fbc7d-4678-4973-9f8b-d0933bc49a64" />


<img width="790" height="400" alt="Screenshot 2026-02-05 at 6 17 40 PM" src="https://github.com/user-attachments/assets/92f786b3-4a5f-4f78-8c9e-fde8f6cc284a" />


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

<img width="700" height="300" alt="Screenshot 2026-02-05 at 6 28 49 PM" src="https://github.com/user-attachments/assets/e27f12ef-bf66-40c2-b196-9d5f58e1c4a6" />

<img width="700" height="300" alt="Screenshot 2026-02-05 at 6 34 23 PM" src="https://github.com/user-attachments/assets/5043c026-524c-499b-9590-faf17994af3b" />

## Semantically Similar word should have similar vector

we can create two dimension ,3d,4d,5d ....nth d vector

Dimension is determined the feature

while creating vector if feature is present then value will be high and not present then value will be low

<img width="700" height="300" alt="Screenshot 2026-02-05 at 7 14 01 PM" src="https://github.com/user-attachments/assets/9d8ce0fe-10fc-477f-b9cf-3fbaa3392d70" />

## Creating Vector embadding We need to trained neural network model

While training it will take more time and money. So, google is created some trained vector. He is created 300 dimenation.

    pip install gensim
        or
    conda activate torch311
    conda install -c conda-forge gensim -y


<img width="700" height="300" alt="Screenshot 2026-02-05 at 7 23 49 PM" src="https://github.com/user-attachments/assets/99879894-9cf3-4f98-a80a-189240cf634d" />

<img width="700" height="311" alt="Screenshot 2026-02-06 at 12 09 48 AM" src="https://github.com/user-attachments/assets/c9dc8c9b-0058-4454-a13e-15ff961146d9" />

<img width="700" height="311" alt="Screenshot 2026-02-14 at 10 44 33 AM" src="https://github.com/user-attachments/assets/2ebef5bc-38dc-4c96-9f35-f16a6686343b" />

<img width="700" height="311" alt="Screenshot 2026-02-14 at 11 11 02 AM" src="https://github.com/user-attachments/assets/59717a46-45af-4ca6-be8e-be83971a13e4" />

<img width="700" height="311" alt="Screenshot 2026-02-14 at 11 13 09 AM" src="https://github.com/user-attachments/assets/8ab5b43a-85cd-470a-b33d-f682a6ea9ed0" />


