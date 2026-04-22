
<img width="814" height="335" alt="Screenshot 2026-04-22 at 11 33 54 AM" src="https://github.com/user-attachments/assets/f8d2f303-25a7-4895-831d-baae52593542" />



### 👉 How do we measure if generated text is good or bad?

       The answer: Loss Function (Cross Entropy Loss)

## 🏗️ Stage in LLM Pipeline

LLM development has two major stages:

### ✅ Stage 1 (Completed)
* Data preparation
* Attention mechanism
* GPT architecture
### 🚀 Stage 2 (Current Focus)
Training the model using loss function

## 🎯 Goal of Training

We want the model to:

* Predict the correct next token
* Reduce incorrect/random outputs

👉 Training = Minimize Loss

## ❌ Problem (Before Training)

Model outputs:

* Input: "Every effort moves"
* Output: "armed H Netflix" ❌

👉 Clearly incorrect → Need training

## 📉 Loss Function Concept

We compare:

* Predicted tokens
* Target tokens

Goal:
👉 Make predicted probabilities of correct tokens close to 1

## 📊 Cross Entropy Loss
### Step-by-step idea:

Extract probabilities of correct tokens:

             P11, P12, P13, ..., P23
Apply log:

            log(P11), log(P12), ...

Take mean:

mean(log(P))

Apply negative:

Loss = - mean(log(P))


<img width="583" height="208" alt="Screenshot 2026-04-21 at 2 04 53 PM" src="https://github.com/user-attachments/assets/183966d5-f243-4dbe-9496-868e0e95698c" />


## 🧮 PyTorch Implementation

Single line does everything:

          torch.nn.functional.cross_entropy(logits, targets)

### Internally it:
* Applies Softmax
* Picks correct probabilities
* Takes log
* Computes mean
* Applies negative

## 🔄 Tensor Transformation

Before loss calculation:

### Logits:
        (2, 3, 50257)
### Flattened:
        (6, 50257)
### Targets:
        (2, 3) → (6)

## 🎯 Objective

Minimize:

      Cross Entropy Loss → 0

👉 Means:

Model is predicting correct tokens with high confidence

## 🤯 Perplexity (More Intuitive Metric)

Perplexity = exponent of loss:

Perplexity=e<sup>loss</sup>

