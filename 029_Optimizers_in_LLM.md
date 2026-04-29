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


## Type of optimizer


<img width="1024" height="1536" alt="7160dbf5-dfb8-478c-ac35-262dc8deb165" src="https://github.com/user-attachments/assets/0dab28a2-1386-445c-8696-f2ed17ed9637" />
