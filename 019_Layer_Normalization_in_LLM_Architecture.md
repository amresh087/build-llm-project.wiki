
## Overview

Layer Normalization is a core component of Transformer-based architectures such as GPT. It is used to stabilize and accelerate training by normalizing the outputs of neural network layers.

In GPT models, Layer Normalization appears multiple times inside Transformer blocks and also before the final output layer.


## Context: Where Layer Normalization Fits in GPT

### High-Level GPT Flow

1. Input Text → Tokenization
1. Token Embeddings + Positional Embeddings
1. Pass through Transformer Blocks
1. Output Layer → Predict Next Token

## Transformer Block Structure

* Each Transformer block contains:
* Layer Normalization
* Masked Multi-Head Attention
* Dropout
* Residual (Shortcut) Connections
* Feed Forward Neural Network
* Another Layer Normalization

👉 Layer Normalization is applied:

* Before attention
* After attention
* Before output layer


## Why Do We Need Layer Normalization?

<img width="700" height="300" alt="Screenshot 2026-04-15 at 12 42 23 PM" src="https://github.com/user-attachments/assets/2b032ee4-76b5-472e-ba79-2360b2f7f3e5" />


<img width="700" height="500" alt="Screenshot 2026-04-15 at 1 19 31 AM" src="https://github.com/user-attachments/assets/04a85f68-13a0-46fd-9ca7-a5346527cff8" />

<img width="700" height="323" alt="Screenshot 2026-04-15 at 1 23 39 AM" src="https://github.com/user-attachments/assets/cacefa60-9152-461b-a395-200003f104f1" />

**After apply Normalization we will get mean will be 0 and variance will be 1**


<img width="700" height="400" alt="Screenshot 2026-04-15 at 1 32 16 AM" src="https://github.com/user-attachments/assets/1b231063-2f39-4697-947a-b6ba32ffbab6" />

### 🧠 Correct Understanding
### 🔷 nn.Linear(5, 6) means:
* 👉 5 input features
* 👉 6 neurons
* 👉 each neuron sees ALL 5 inputs

### 📐 What each neuron actually does

Each neuron computes:

<img width="591" height="198" alt="Screenshot 2026-04-15 at 2 16 33 PM" src="https://github.com/user-attachments/assets/acebdc64-b751-4e18-9ca6-3e13e06312f4" />

Each neuron learns 1 pattern from all 5 inputs

### 🔢 So what are 6 neurons doing?
Each neuron learns a different pattern

Neuron | Learns
--     |  --
1 | pattern A from 5 inputs
2 | pattern B from 5 inputs
3 | pattern C from 5 inputs
4 | pattern D from 5 inputs
5 | pattern E from 5 inputs
6 | pattern F from 5 inputs

</div></div>

Training deep neural networks can be unstable due to:

### 1. Vanishing Gradient Problem
* Gradients become too small
* Learning stops

### 2. Exploding Gradient Problem
* Gradients become too large
* Training becomes unstable

### 3. Internal Covariate Shift
* Input distribution to layers keeps changing during training
* Slows down convergence

## ✅ Benefits of Layer Normalization

Benefit    |    Explanation
--         |    --
Stable Training | Prevents exploding/vanishing gradients
Faster Convergence | Reduces internal covariate shift
Batch Independent | Works even with small batch sizes
Better for Transformers | Ideal for sequential models like GPT

## ⚙️ Core Idea of Layer Normalization

For each layer output:

1. Compute Mean (μ)
1. Compute Variance (σ²)
1. Normalize each value
📌 Formula
<img width="405" height="191" alt="Screenshot 2026-04-14 at 8 05 23 PM" src="https://github.com/user-attachments/assets/284d48c1-58ec-4f19-b26c-e14853aea68b" />

## 🔍 Example

Given outputs:

x = [1.1, 0.8, 2.3, 4.4]

Steps:

1. Compute mean = 2.15
1. Compute variance
1. Apply normalization
### 🎯 Result:
Mean ≈ 0
Variance ≈ 1

## 🧪 Batch-Level Behavior

For a batch:

* Each row is normalized independently
* Normalization is applied across features (columns)

Example:

Batch shape: (2, 5)

Output shape: (2, 6)

Each row:

* Mean → 0
* Variance → 1

## 🏗️ Implementation Logic (PyTorch Style)
Step-by-Step:

`mean = x.mean(dim=-1, keepdim=True)`
`var = x.var(dim=-1, keepdim=True, unbiased=False)`

`x_norm = (x - mean) / torch.sqrt(var + eps)`


## 🎛️ Learnable Parameters: Scale & Shift

Layer Normalization includes two trainable parameters:

* γ (gamma) → scale
* β (beta) → shift

## 📌 Final Output Formula

<img width="554" height="156" alt="Screenshot 2026-04-14 at 8 12 28 PM" src="https://github.com/user-attachments/assets/40d9d87b-f635-4a45-8d1c-7c51f3efc9e4" />


<img width="600" height="300" alt="Screenshot 2026-04-14 at 8 15 07 PM" src="https://github.com/user-attachments/assets/2be8860c-9a60-44a0-bed2-bbbcd1a0f226" />


## 🔄 Layer Normalization vs Batch Normalization

Feature | Layer Norm | Batch Norm
  --    | --         |      --
Depends on Batch Size | ❌ No | ✅ Yes
Works with Small Batches | ✅ Yes | ❌ No
Used in Transformers | ✅ Yes | ❌ Rare
Normalization Axis | Features | Batch


## 👉 Layer Norm is preferred in LLMs because

* Works with variable sequence lengths
* Better for distributed training

## 📌 Where It Appears in GPT

Layer Normalization is used:

1. Before Multi-Head Attention
1. After Multi-Head Attention
1. Before Output Layer

👉 Total: 3 times per Transformer block flow

## 🧩 Summary
* Layer Normalization ensures:
   *  Mean = 0
   *  Variance = 1
* Stabilizes training
* Prevents gradient issues
* Speeds up convergence
* Essential in Transformer architecture

# How neural networks Trained

<img width="700" height="400" alt="Screenshot 2026-04-14 at 2 55 27 PM" src="https://github.com/user-attachments/assets/e6916873-53b6-4504-ace8-4fb12336fc9a" />

## Gradient(Slope)ढलान / परिवर्तन की दर (rate of change) = how much each weight contributed to the error

<img width="500" height="300" alt="Screenshot 2026-04-14 at 10 19 52 PM" src="https://github.com/user-attachments/assets/1570c25d-b1bc-4702-85c4-da20773bac4e" />

👉 It tells:

* Which weight is wrong
* How much to change it
* In which direction

## 1️⃣ Forward Pass

`Input → Hidden Layers → Output`

Model makes prediction

Example:

`Input → [Layer1] → [Layer2] → Output`

## 2️⃣ Compute Loss

Compare prediction vs actual value

Example:

* Predicted = 0.8  
* Actual = 1  
* Loss = error

## 3️⃣ Backward Pass (Gradient Calculation)

Now comes gradient 👇

👉 We calculate:

“How much each weight affected the loss?”


        If Gradient magnitude is big training is unstable if Gradient magnitude then it is good



## 📌 What is ReLU?


<img width="670" height="425" alt="Screenshot 2026-04-15 at 12 53 38 PM" src="https://github.com/user-attachments/assets/74879aa8-0aa9-4aad-a64d-1a538ea7368c" />

ReLU is an activation function used in neural networks to introduce non-linearity.

It decides:
👉 “Should this neuron fire or not?”

### 📐 Formula

ReLU(x)=max(0,x)

### 🧠 Meaning of Formula

If input is positive → keep it 

If input is negative → make it 0

📊 Example

Input (x) | ReLU(x)
 --       |   --
-3 | 0
-1 | 0
0 | 0
2 | 2
5 | 5


non-linear transformation

👉 So stacking layers becomes powerful:

* can learn curves
* patterns
* complex decision boundaries

### 🧠 Simple analogy
* Linear network = ruler 📏
  *   Only straight lines
* Non-linear network = flexible wire 🧵
  *   Can bend and fit any shape


## 🎯 Key Rule

👉 dim = the axis you reduce or operate along

Another way to think:

* dim=0 → go vertically ↓
* dim=1 → go horizontally →
* dim=-1 → last direction

### 🎓 Student Marks Sheet Example
        [
          [80, 70, 90],   ← Student A
          [60, 85, 75]    ← Student B
        ]

Rows → Students

Columns → Subjects (Math, Science, English)


## 🔍 What each dim means
### ✅ dim = 0 → ↓ Compare students (vertical)

👉 Look down the column

* Math:    80 vs 60
* Science: 70 vs 85
* English: 90 vs 75

 You are comparing Student A vs Student B Per subject

### 🧠 Meaning:

“Across students”

### ✅ dim = 1 → → Compare subjects (horizontal)

👉 Look across the row

* Student A: 80 → 70 → 90
* Student B: 60 → 85 → 75

✔️ You are comparing subjects within a student

### 🧠 Meaning:

“Within each student”

### ✅ dim = -1 → same as dim = 1

👉 Last dimension = subjects

✔️ So:

dim = -1 == dim = 1

### 🧠 Meaning:

“Go inside each row and compare values”


## keepdim=TRUE

mean data wil show like matrix if you put false then 
