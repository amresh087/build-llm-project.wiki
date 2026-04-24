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

