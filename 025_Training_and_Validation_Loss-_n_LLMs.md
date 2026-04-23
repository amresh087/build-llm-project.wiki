## Current Focus:
* Apply loss calculation on real dataset
* Compute:
   * Training Loss
   * Validation Loss

## 📚 Dataset Used
* Book: The Verdict
* Author: Edith Wharton
* Published: 1906
* Size:
    * ~20,000 characters
    * ~5,000 tokens (after tokenization)

## 🔤 Tokenization
Method:
* Byte Pair Encoding (BPE)
Tool:
* tiktoken

Key Idea:
 * Tokens are subwords, not full words

Examples:

      "t" → token
      "th" → token
      "thought" → multiple tokens

## ✂️ Train-Validation Split
* Training Data: 90%
* Validation Data: 10%

Why?

To evaluate performance on unseen data, not just memorized data.

## ⚙️ Important Parameters
1. Context Size
* Number of tokens model sees
* Example:
   * Demo: 4
   * Actual: 256
2. Stride
* Step size for moving window
* Two options:
    * Stride = 1 → Overlapping inputs
    * Stride = Context Size → No overlap (used in GPT)