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


$$
P_i = \frac{e^{z_i}}{\sum_j e^{z_j}}
$$	​

	​


This converts logits into:
