<img width="691" height="271" alt="Screenshot 2026-04-16 at 2 54 37 PM" src="https://github.com/user-attachments/assets/a26e9fe9-2fdf-4aba-90ed-e6297f771b8e" />

<img width="700" height="400" alt="Screenshot 2026-04-16 at 3 45 09 PM" src="https://github.com/user-attachments/assets/5a14e3ce-c104-4489-96c8-3cd0f4beb83e" />


<img width="700" height="324" alt="Screenshot 2026-04-16 at 3 50 44 PM" src="https://github.com/user-attachments/assets/2e3a5ee4-9032-4ebf-927e-2867e529396b" />



## ⚡ GELU Activation Function
### 📌 Definition

The GELU function is defined as:

GELU(x)=x⋅Φ(x)

Where:
* Φ(x) = cumulative distribution function (CDF) of a Gaussian distribution

## 🔢 Practical Approximation (used in GPT-2)

<img width="607" height="99" alt="Screenshot 2026-04-16 at 3 34 50 PM" src="https://github.com/user-attachments/assets/6369aa8d-936f-4d52-b64b-675daad960f7" />

### 🤔 Why not ReLU?

ReLU:
* Output = 0 for negative inputs
* Not differentiable at 0
* Can cause dead neurons


## 📊 Intuition

For large positive 𝑥

x: behaves like ReLU

For negative 𝑥

x: small non-zero values (not zero)

👉 Meaning: Instead of abruptly cutting values (like ReLU), GELU smoothly scales them

## 🧠 Feed Forward Neural Network (FFN)
### 📌 Purpose
* Processes each token independently
* Enhances representation power
* Works after attention layer

## 🏗️ Architecture

The FFN consists of:

Input → Linear → GELU → Linear → Output

## 🔢 Dimensions (Example from GPT-2)
* Input embedding size: 768
* Expanded size: 4 × 768 = 3072
* Output size: 768


<img width="653" height="457" alt="Screenshot 2026-04-16 at 4 29 52 PM" src="https://github.com/user-attachments/assets/154b8d58-44d8-45af-856f-f46d91827e0d" />

<img width="700" height="500" alt="Screenshot 2026-04-16 at 11 17 27 PM" src="https://github.com/user-attachments/assets/7b67a3ec-e340-4c8a-afba-db31dc2b7467" />


## What “expansion and contraction” means

In neural networks (especially modern architectures), this usually refers to:

### Expansion: Increasing the dimensionality (more neurons/features)

### Contraction: Reducing dimensionality (compressing information)

In a Transformer architecture, this happens inside the feed-forward layer:

### Step-by-step flow:

Input vector:

Dimension = 512

1. Expansion

       512 → 2048 mean input*4 () when we are expansion mean adding more neuron if more neuron then it will capture more feature

2. Non-linearity (ReLU/GELU)

Adds complexity (important!)

3. Contraction

     2048 → 512

### 🔹 Why this works (key insight)

Without expansion:
* Model is limited → less expressive

Without contraction:
* Model becomes noisy and inefficient

Together:
* Expansion explores possibilities
* Contraction filters them

👉 This leads to richer feature learning

### 🔹 Real-world analogy

Think of a team solving a problem:

* Expansion = everyone gives ideas
* Contraction = best ideas are selected


### 🔹 Key Difference (Very Important)
Component | What it does
--        |    --
Feed Forward Network | Modifies internal features of one token
Multi-Head Attention | Captures relationships between tokens

### 🧠 Multi-Head Attention
      "bank" looks at:
      "approved"
      "loan"
Understands meaning = financial institution

👉 Context understanding happens here

### 🔧 Feed Forward Network
* Takes token "bank" (vector of size 768)
* Modifies its internal representation:
   * Enhances relevant features
   * Suppresses irrelevant ones

👉 No interaction with other tokens here

### 🔹 Simple Analogy
* Attention = conversation between words
* FFN = internal thinking of each word


## 🔹 What is a Linear Layer? (Easy Way)

Think of a linear layer like a smart mixer.

* 👉 You give it numbers (your token vector),
* 👉 It mixes them using learned rules,
* 👉 And gives you new numbers.

Mathematically it is:

      𝑦=𝑊𝑥+𝑏


<img width="776" height="246" alt="Screenshot 2026-04-16 at 11 27 52 PM" src="https://github.com/user-attachments/assets/f339329c-a8a4-42b4-9fa2-417c2e078dd9" />

## 🔹 Simple Analogy

### 🎨 Like mixing colors

Input:

* Red = 1
* Blue = 2
* Green = 3

Linear layer:

Mixes them in different proportions

Output:

* Purple-ish = 4.5
* Dark tone = -1.2
* Bright tone = 7.8

👉 Each output is a combination of all inputs

## 🔹 In Neural Network (Token Example)

A token (word) is like:

     [768 numbers]

Linear layer does:
* Takes all 768 numbers
* Mixes them
* Produces new numbers

👉 It changes how the model “understands” the word

### 🔹 In Feed Forward Network

Inside a Transformer architecture:

### Step 1: First Linear Layer (Expand)

768 → 3072

👉 “Let’s think in more detail”

### Step 2: Activation

👉 Adds intelligence (non-linearity)

### Step 3: Second Linear Layer (Shrink)

3072 → 768

👉 “Keep only useful info”

# Linear Layer

 we can say adding neuron. if we are adding more neuron then more fature and more pattern


