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