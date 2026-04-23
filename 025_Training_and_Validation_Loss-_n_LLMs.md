## Current Focus:
* Apply loss calculation on real dataset
* Compute:
   * Training Loss
   * Validation Loss

## 📚 Dataset Used
* Book: The Verdict
* Author: Edith Wharton
* Published: 1906
* Size:
    * ~20,000 characters
    * ~5,000 tokens (after tokenization)

## 🔤 Tokenization
Method:
* Byte Pair Encoding (BPE)
Tool:
* tiktoken

Key Idea:
 * Tokens are subwords, not full words

Examples:

      "t" → token
      "th" → token
      "thought" → multiple tokens

## ✂️ Train-Validation Split
* Training Data: 90%
* Validation Data: 10%

Why?

To evaluate performance on unseen data, not just memorized data.

## ⚙️ Important Parameters
1. Context Size
* Number of tokens model sees
* Example:
   * Demo: 4
   * Actual: 256
2. Stride
* Step size for moving window
* Two options:
    * Stride = 1 → Overlapping inputs
    * Stride = Context Size → No overlap (used in GPT)


## 📦 Batch Processing

Instead of one input, we process batches.

Example:
* Batch size = 2
* Each input = 4 tokens
Tensor Shape:
(batch_size, context_size)
→ (2, 4)

## 🤖 GPT Model Pipeline
Steps:

1. Tokenization
1. Token Embedding
1. Positional Embedding
1. Dropout
1. Transformer Block
1. Output Layer → Logits



## 📊 Logits → Probabilities
### Step 1: Logits
* Raw outputs from model
* Size:
* (context_size × vocab_size)
### Step 2: Softmax

* Converts logits → probabilities

## 🎯 Prediction

For each token:

* Choose index with highest probability
* Map to word


## 📉 Loss Calculation
### Target Example:
   had always thought Jack

Process:

1. 1. Get probability of correct tokens:

      P₁, P₂, P₃, P₄

1.  Apply log:

      log(P₁), log(P₂), ...

1. Compute mean
1. Take negative


📌 Final Loss Formula

(Using cross entropy / negative log likelihood)

## 🧮 Batch Loss

Steps:

1. Flatten logits
1. Flatten targets
1. Apply cross entropy


## 🔁 Full Dataset Loss
Process:
1. Loop over batches
1. Compute loss per batch
1. Average across all batches

## 📦 Data Loader

Used to:

* Create batches
* Manage input-target pairs
* Config:
  * Batch size = 2
  * Context size = 256
  * Stride = 256

## 📏 Tensor Shapes (Example)

Training:
       (9 batches, 2 samples, 256 tokens)

Validation:
         (1 batch, 2 samples, 256 tokens)

## 🚀 Execution

Steps:

* Load dataset
* Tokenize
* Create input-target pairs
* Pass through GPT model
* Compute loss

## ⏱️ Performance
* Runs in ~30 seconds (CPU)
* Scalable to large datasets

## 💰 Real-World Comparison

Example:

LLaMA 7B training:
* 84,320 GPU hours
* 2 trillion tokens
* ~00,000 cost
	​
