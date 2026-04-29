An optimizer is the part of training that updates the model’s weights so the model makes fewer mistakes next time.

Think of it like this:

* Model = student
* Loss = exam mistakes
* Gradient = what went wrong
* Optimizer = teacher deciding how to improve

## Type of optimizer

### 1. SGD (Stochastic(Random) Gradient Descent)

Idea

Take a small step after every mistake.

Example

If prediction is wrong:

* adjust weights a little
* try again
* repeat millions of times

Formula

Same basic formula above.

### Problem

SGD can be:

* slow
* unstable
* stuck in bad positions

Like walking downhill very slowly.

