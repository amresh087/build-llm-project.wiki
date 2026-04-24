## Top-k Sampling in LLM 
When a Large Language Model (LLM) generates text, it does not directly choose one word.

Instead, it first predicts probabilities for all possible next words.

Example:

Input:

         I love to drink

The model may predict:


Word | Probability
-- | --
tea | 0.40
coffee | 0.30
water | 0.15
juice | 0.08
pizza | 0.02
elephant | 0.0001

### Now the question is:

Which word should the model choose?

This is where Top-k Sampling comes in.


## What is Top-k Sampling?

Top-k sampling means:

Keep only the top k most probable words
and ignore all the rest.

Then randomly choose from those top-k words

Example

Suppose:

k = 3

Then we keep only:

Word | Probability
--   |  --
tea | 0.40
coffee | 0.30
water | 0.15

And remove:

* juice
* pizza
* elephant

### Now the model picks randomly from:

          tea, coffee, water

but words with higher probability are still more likely.

So:

* tea is most likely
* coffee is second
* water is third

### Why do we need Top-k?

Without Top-k:

The model might pick weird words like:

I love to drink elephant

which makes no sense.

Top-k helps by:

* removing bad choices
* keeping only good candidates
* making text more natural