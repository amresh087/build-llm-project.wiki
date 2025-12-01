# How does GPT-3 really work

## Orginal Transformer Architecture Research Paper

         In this architecture, encoder and decoder both present and this paper is published in 2017

https://arxiv.org/pdf/1706.03762


## GPT Transformer Architecture Research Paper come after above paper

         In this architecture, only decoder present and this paper is published in 2018

https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf


In the first research paper one of the main draw back is it is needed **Labeled data** 


## Example for Labeled data

     Raw text=Regular text without any labeling information

     First training stage of LLM is also called Pre-training

     After obtaining the pre-trained LLM, we can futher train on the Labeled data(fine-tuning)

There are two type fine-tuning.

**1. Instruction fine-tuning :**  Labeled dataset consists of instraction like answer pairs. For example text translation, airline customer support.

**2. Fine-tuning for classification task:**. Labeled dataset consists of text & associated labeles. For example email-spam

