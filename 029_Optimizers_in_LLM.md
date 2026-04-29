An optimizer is the part of training that updates the model’s weights so the model makes fewer mistakes next time.

Think of it like this:

* Model = student
* Loss = exam mistakes
* Gradient = what went wrong
* Optimizer = teacher deciding how to improve


### Loss says:

     "You are wrong"

Example:
* Input → "I love to eat"
* Prediction → "car"
* Correct → "pizza"

So loss becomes high.

### Gradient says:

       "Move weights in this direction"

Example:
* Prediction is too wrong, so gradient says:
* Increase some weights, decrease others


### Optimizer says:
        "Okay, I will update the weights"
Example:

## $$w_{new} = w_{old} - \eta \cdot gradient$$

If:

* Old weight = 5
* Learning rate = 0.1
* Gradient = 2

Then:

## $w_{new} = 5 - 0.1*2 =4.8 $

Now model becomes better.


Optimizer | One-Line Summary | Pro | Con | Real-Time Example
--        |        --        |  -- |  -- | ---
SGD | Updates weights using the current gradient only (simple step-by-step learning). | Simple and low memory | Slow and can zig-zag | Walking downhill step by step
Momentum | Uses past gradients also, so learning becomes faster and smoother. | Faster than SGD | May overshoot | Rolling a ball downhill
AdaGrad | Gives each parameter its own learning rate based on past gradients | Good for sparse data | Learning rate becomes too small | Learning rare words faster in NLP
RMSProp | Uses recent gradients to keep learning stable and avoid very small learning rates. | Fixes AdaGrad slowdown | Needs careful tuning |  Focusing on recent mistakes in exams
Adam | Combines Momentum + RMSProp for smart, fast, and stable learning. | Fast, stable, widely used | Can overfit sometimes | Smart driving using speed + road conditions
AdamW | Adam + proper weight decay, best for modern LLMs like GPT and BERT. | Best for LLMs and transformers | Slightly more complex | Preparing for exam smartly without bad habits
Nadam | Adam + Nesterov Momentum, predicts future movement for better updates. | Smarter future-aware updates | More computation | Predicting next turn while driving
Adadelta | Improved AdaGrad that prevents learning rate from becoming too small. | Avoids tiny learning rates | Less used in modern LLMs | Adjusting study speed without becoming too slow




## Type of optimizer


<img width="1024" height="1536" alt="7160dbf5-dfb8-478c-ac35-262dc8deb165" src="https://github.com/user-attachments/assets/0dab28a2-1386-445c-8696-f2ed17ed9637" />
