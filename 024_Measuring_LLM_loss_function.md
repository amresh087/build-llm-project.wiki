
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

<img width="700" height="250" alt="Screenshot 2026-04-22 at 11 33 54 AM" src="https://github.com/user-attachments/assets/93a6285e-32bb-419e-b441-b1fe48f0b8b0" />

<img width="700" height="250" alt="Screenshot 2026-04-22 at 1 13 55 PM" src="https://github.com/user-attachments/assets/9b5a76d9-aafd-48b0-b573-444df4dd5ac5" />

<img width="700" height="250" alt="Screenshot 2026-04-22 at 1 14 29 PM" src="https://github.com/user-attachments/assets/b7a0cac3-ec94-4d1a-94f2-7182ef215e35" />

<img width="700" height="250" alt="Screenshot 2026-04-22 at 1 16 59 PM" src="https://github.com/user-attachments/assets/223f3594-74f8-4f35-913a-7016a2523a7c" />


Extract probabilities of correct tokens:

             P11, P12, P13, ..., P23
Apply log:

            log(P11), log(P12), ...

Take mean:

mean(log(P))

Apply negative:

Loss = - mean(log(P))


<img width="583" height="208" alt="Screenshot 2026-04-21 at 2 04 53 PM" src="https://github.com/user-attachments/assets/183966d5-f243-4dbe-9496-868e0e95698c" />



## Probabilities are very small numbers

In models (like language models), we multiply many probabilities:

P(sentence)=P(w1)×P(w2)×P(w3)×...........

Example:

       0.01 × 0.02 × 0.005 × ...

### 👉 This quickly becomes extremely tiny (close to 0)
### 👉 Computers struggle with this → underflow problem


## Log converts multiplication → addition

This is the main reason:

         log(a×b×c)=loga+logb+logc

         log(a⋅b⋅c)=loga+logb+logc

So instead of:

          0.01 × 0.02 × 0.005

We compute:

        log(0.01) + log(0.02) + log(0.005)

### 👉 Much more numerically stable

* Log is monotonic → doesn’t change the result
* But makes gradients smoother
* Easier for algorithms like gradient descent


<img width="700" height="500" alt="Screenshot 2026-04-22 at 1 48 39 PM" src="https://github.com/user-attachments/assets/9e1f4f60-c2be-49e2-8531-9f51d8eb72fd" />

<img width="700" height="273" alt="Screenshot 2026-04-22 at 1 49 53 PM" src="https://github.com/user-attachments/assets/2387911c-323a-4749-bd80-054b75d10b01" />

### 🔹 What does flatten mean?

👉 Flatten = convert multi-dimensional data into a 1D (single row) vector

### 🔹 Example

Suppose you have a matrix (2D):

[[1, 2, 3],
 [4, 5, 6]]

After flatten:

[1, 2, 3, 4, 5, 6]

👉 You just “unroll” everything into one line.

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

### Perplexity बताता है कि मॉडल कितना confused है

* अगर perplexity कम है → मॉडल confident है (अच्छा)
* अगर perplexity ज्यादा है → मॉडल confused है (खराब)

