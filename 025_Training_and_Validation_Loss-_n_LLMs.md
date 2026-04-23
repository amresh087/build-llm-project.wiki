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