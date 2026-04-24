When an LLM predicts the next word, it does not think like humans.

It does this:

1. Looks at previous words
1. Calculates scores for all possible next words
1. Converts scores into probabilities
1. Picks one word

The important question is:

### How should it pick that word?

This is where Temperature is needed.


## Step 1: Model Produces Raw Scores (Logits)
Example:

Input:

“I drink hot ____”

Model predicts:

Word | Logit (score)
--   |  --
tea | 8.0
coffee | 7.5
water | 3.0
laptop | 0.5

These are not probabilities yet.

They are just confidence scores.

Higher score = model thinks more likely.

## Step 2: Softmax Converts Scores to Probability

<img width="385" height="114" alt="Screenshot 2026-04-24 at 4 27 34 PM" src="https://github.com/user-attachments/assets/5d1094e6-8e74-496e-9a57-5bb9b4b58927" />

This converts logits into:


Word | Probability
--   |  --
tea | 60%
coffee | 35%
water | 4%
laptop | 1%

Now model can choose a word.

### Problem Without Temperature

If we always choose highest probability:

Output becomes boring

Example:

Every time:

     tea
     tea
     tea
     tea

No creativity.

This is bad for:

      stories
      chatting
      brainstorming
      poetry
      natural conversation

The model becomes robotic.

Another Problem

If probabilities are too flat:

Word | Probability
--   |  --
tea | 30%
coffee | 28%
laptop | 20%
dinosaur | 22%

Now model may choose nonsense.

This is bad for:

      coding
      math
      legal answers
      medical tasks
      Too much randomness = dangerous.

### So We Need Control

We need a way to say:

### “Be more confident”

OR

### “Be more creative”

That control is called:

### Temperature


What Temperature Actually Does

It changes logits before softmax:
	​
<img width="385" height="114" alt="Screenshot 2026-04-24 at 4 27 34 PM" src="https://github.com/user-attachments/assets/f10f303f-c381-4fa7-a7d8-0a6943e3f0c5" />

where:

z = original score

T = temperature

## Why Divide by T?

This is the key idea.

### Case 1: Low Temperature (T < 1)

Example:

T = 0.5

Then:

8/0.5=16

7.5/0.5=15

The gap becomes BIGGER.

So:

top word becomes much stronger

weak words become weaker

Result:

More confident output

Like:

“Definitely tea.”

Useful for:

* code generation
* calculations
* factual answers

### Case 2: High Temperature (T > 1)

Example:

T = 2

Then:

8/2=4

7.5/2=3.75

The gap becomes SMALLER.

Now probabilities become more balanced.

Result:

More creative output

Like:

“Maybe tea, maybe coffee.”

Useful for:

* storytelling
* creative writing
* idea generation


## Real-Life Analogy

Think of job interview answers.

### Low Temperature Person

Interviewer asks:

        “Tell me about yourself”

Candidate says:

        “I am a software engineer with 5 years experience.”

Clear. Safe. Predictable.

### High Temperature Person

Candidate says:

        “I see myself as a builder of digital experiences…”

Creative. Interesting. Risky.

## Why Not Always Use Low Temperature?

Because then LLM becomes:

Too repetitive

Example:

Ask:

Write 10 story ideas

It may generate:

* Boy meets dragon
* Boy meets dragon again
* Boy meets dragon in forest

Very boring.

## Why Not Always Use High Temperature?

Because then LLM becomes:

Too unreliable

Example:

Ask:

Write SQL query

It may generate wrong syntax.

Dangerous.

## Real Requirement
Different tasks need different behavior.

Task | Best Temperature
--   |  --
Coding | Low
Math | Low
Medical QA | Low
Story Writing | High
Marketing | High
Brainstorming | High

That is why temperature is required.


## Deep Truth

Temperature does NOT change knowledge.

It changes:

### Decision style

Not:

### Intelligence

Same brain

Different behavior
