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


<img width="1028" height="389" alt="Screenshot 2026-04-16 at 3 58 39 PM" src="https://github.com/user-attachments/assets/d896162b-b556-4862-b10a-334508fe1db7" />
