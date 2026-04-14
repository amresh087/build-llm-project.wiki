## What You Have Learned So Far

### 1. Tokenization

Converts raw text into tokens

Example:

       "Every effort moves you"
     → ["Every", "effort", "moves", "you"]

### 2. Token Embeddings

Converts tokens → vectors

Example:

      token_id → 768-dimensional vector

<img width="400" height="200" alt="Screenshot 2026-04-14 at 6 36 44 PM" src="https://github.com/user-attachments/assets/1b8617eb-3850-4a6e-8e91-e0ff80f54523" />

<img width="400" height="200" alt="Screenshot 2026-04-14 at 6 37 25 PM" src="https://github.com/user-attachments/assets/cab87c80-1d9e-4225-99e7-fc4a9d2d2ea6" />

### 3. Positional Embeddings

Adds position awareness

Important because transformers don’t understand sequence order naturally

**Positional Embeddings is really depend on context size**

<img width="500" height="300" alt="Screenshot 2026-04-14 at 6 52 33 PM" src="https://github.com/user-attachments/assets/bdf0e466-33a0-4451-8dda-07691b8e4531" />


### 4. Attention Mechanism (Core Concept)

Self-attention

Causal attention

Multi-head attention

👉 Output: Context Vectors

Richer than embeddings

Capture relationships between words

      Multi-head attention finds relationships, but it does NOT know order.
      Positional embedding gives the order (sequence).

### What Multi-Head Attention Does

It learns: Which words are related. How strongly they influence each other

Example:
      "dog bites man"

Attention can learn:

"dog" → related to "bites"

"man" → related to "bites"

✅ So yes — it captures relationships

### But what it DOESN’T know

Attention treats input like a set (bag of words)

So these look SAME to attention:

"dog bites man"
"man bites dog"

👉 Relationships exist in both

👉 But meaning is completely different ❌

### Role of Positional Embedding

Positional embedding adds:

👉 "Who comes first, second, third..."

## LLM Architecture (Bird’s Eye View)

       Input Text
            ↓ 
       Tokenization
            ↓
       Token IDs
            ↓
      Token Embedding + Positional Embedding
            ↓
      Transformer Blocks (multiple layers)
            ↓
      Output Layer (Logits)
            ↓
      Next Token Prediction


## Key Idea

     LLM = Deep Neural Network made of stacked Transformer Blocks

## Transformer Block (Core Building Unit)

Each Transformer Block contains:

1. Layer Normalization
1. Masked Multi-Head Attention
1. Dropout
1. Residual (Shortcut) Connection
1. Feed Forward Neural Network
1. GELU Activation
1. Another Dropout + Residual


<img width="698" height="690" alt="Screenshot 2026-04-14 at 3 39 20 PM" src="https://github.com/user-attachments/assets/639b13e1-64f2-4861-b6ac-5f0e0e541dd1" />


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


## Forword Method

Forword is responsible to return next word or you can say it is predicting next word and return back to you


Forword method is return called **logits**

### Let us explain logits

Logits = raw output scores from a model (before converting to probabilities)

In simple terms:

The model does NOT directly give probabilities

It first gives scores → called logits

### Simple Example

Input:

    "I love"

Model output (logits):

       you   → 2.5  
       pizza → 1.2  
       code  → 0.5

👉 These are not probabilities

👉 Just raw scores

<img width="483" height="432" alt="Screenshot 2026-04-14 at 7 15 32 PM" src="https://github.com/user-attachments/assets/793153df-435f-4167-a99b-1e8458b62301" />

## Let us know how internal work logits

logits will check in all vocabalry mean token size=vocabalry size

do not confuse every token having multiple features

<img width="700" height="400" alt="Screenshot 2026-04-14 at 7 24 43 PM" src="https://github.com/user-attachments/assets/aab75e3f-fa00-43f4-869b-25dc615cbd21" />


<img width="700" height="400" alt="Screenshot 2026-04-14 at 7 26 37 PM" src="https://github.com/user-attachments/assets/41301b67-a686-4349-beba-73f0ed684bb5" />



