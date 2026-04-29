An optimizer is the part of training that updates the model’s weights so the model makes fewer mistakes next time.

Think of it like this:

* Model = student
* Loss = exam mistakes
* Gradient = what went wrong
* Optimizer = teacher deciding how to improve

## Type of optimizer

<details>
<summary> ### 1. SGD (Stochastic(Random) Gradient Descent)</summary>

### 1. SGD (Stochastic(Random) Gradient Descent)

**Idea**

Take a small step after every mistake.

**Example**

If prediction is wrong:

* adjust weights a little
* try again
* repeat millions of times

**Formula**

Same basic formula above.

### Problem

SGD can be:

* slow
* unstable
* stuck in bad positions

Like walking downhill very slowly.

</details>

### 2. Momentum

Problem with SGD

Imagine pushing a heavy ball.

**Without momentum:**

* stop
* start
* stop
* start

Very slow.

**Solution**

Momentum remembers previous direction.

If direction was good before,
keep moving faster.

**Real Life Example**

**Cycling:**

Even if you stop pedaling,
bike keeps moving.

That is momentum.

**Benefit**
* faster convergence
* less zig-zg movement

