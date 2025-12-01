<details>
<summary>Example for Labeled data</summary>

     Raw text=Regular text without any labeling information

     First training stage of LLM is also called Pre-training

     After obtaining the pre-trained LLM, we can futher train on the Labeled data(fine-tuning)

There are two type fine-tuning.

**1. Instruction fine-tuning :**  Labeled dataset consists of instraction like answer pairs. For example text translation, airline customer support.

**2. Fine-tuning for classification task:**. Labeled dataset consists of text & associated labeles. For example email-spam

</details>

<details>
<summary>Simple explained for Label Data</summary>


     It’s the data that already has tags, answers, categories, or correct labels attached to it.
     Models learn patterns from these correct labels.

📌 **Example 1: Text Classification**

        Input text:
        “Reliance stock is going up because of strong quarterly results.”

        Label:
        “Positive Sentiment”

        This pair → (text, label) is labeled data.

📌 **Example 2: Spam Detection**

      Email:
      “You won ₹1,00,000! Click to claim.”

      Label:
     “Spam”

     This helps the model learn how spam looks.

📌 **Example 3: Chatbot Intent Detection**

     User message:
     “Book a flight from Delhi to Mumbai tomorrow.”

     Label:
     “Flight Booking Intent”

📌 **Example 4: Question → Answer (for LLM fine-tuning)**

    This is especially useful for training LLMs.

    Question:
    “What is the capital of India?”
    Answer:
    “New Delhi”

    This question-answer pair is labeled data.


📌 **Example 5: Stock Market LLM Example**

     If you want an LLM for trading:

    Input:
    “Bank Nifty showing bearish divergence on RSI.”
    Label:
    “Sell Signal”

     or

     Input:
     “NIFTY50 broke major resistance with high volume.”
     Label:
    “Buy Signal”

     Your LLM learns trading patterns from such examples.


## Why is labeled data important?

✔ Teaches LLMs the correct behavior
✔ Improves accuracy
✔ Helps in fine-tuning to a specific domain (finance, medical, law, etc.)


</details>


<details>
<summary>Research Paper 1</summary>


# [Research Paper 1 Link](https://arxiv.org/pdf/1706.03762)

## Orginal Transformer Architecture Research Paper

         In this architecture, encoder and decoder both present and this paper is published in 2017


</details>


<details>
<summary>Research Paper 2</summary>

# [Research Paper 2 Link](https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf)

## GPT Transformer Architecture Research Paper come after above paper

         In this architecture, only decoder present and this paper is published in 2018
       
In this paper introduce concept called **Genrative Pre-Training** Main idea is unsuperwised learning mean Labeled data is scarce(not easly available). What is done here is that the text which is not used labeled so let us say you have a sentence, you used that sentance in training data and next word prediction which is in the sentence itself as the testing. So everything self content and you do'nt need to provide Label.



      Although large unlabeled text corpora are abundant,
      labeled data for learning these specific tasks is scarce, making it challenging for
      discriminatively trained models to perform adequately. We demonstrate that large
      gains on these tasks can be realized by generative pre-training of a language model
      on a diverse corpus of unlabeled text, followed by discriminative fine-tuning on each
      specific task. 


When published Research Paper-2 then taken diagram from paper-1 removed encoder and they said that if we trained LLM on huge amount of data set to just predict the next word in an unsupervised learning manner. It could really imporve language understanding and they called the training phase as genrative pre-training why genrative becuase we are genrative the next word. OpenAI is also release the blog about this **Improving language understanding with unsupervised learning**

### [OpenAi blog for Improving language understanding with unsupervised learning](https://openai.com/index/language-unsupervised/)

Our approach is a combination of two existing ideas: [transformers⁠](https://arxiv.org/abs/1706.03762) and [unsupervised pre-training⁠](https://arxiv.org/abs/1511.01432).

</details>


<details>
<summary>Research Paper 3</summary>

# [Research Paper 3 Link](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf)

    In 2019 Research Paper-3 published called **language models are unsupervised multitask learners**. What they basically did is they just
    took more amount of data than was used in the earlier paper and they also used genrative pre-tarined network and you can see that 
    they actually showed four type of genrative pre-trained networks they showed a smaller model, slightly larger model and largest 
    model which they used 1542 Millions mean 1 Billion parameters.

So, Here we can see I have just shown a diagram

<img width="866" height="297" alt="Screenshot 2025-12-01 at 8 39 39 PM" src="https://github.com/user-attachments/assets/af8dfab7-5a10-4da5-9db8-1af346af7db1" />

Here, we can see they released four things gpt2 small, gpt2 mediuam, gpt2 large and gpt2 extra large.

This was first time when a paper was published in which large langage model was so large in fact 1 billion parameters were used to gpt2 extra large and it led to very very good results. At that time OpenAI was already working more complex and more advance Gpt modeles. But when this paper was released in fact even this is very good number of citation(A citation means giving credit to the source of information you used)
</details>

<details>
<summary>Research Paper 4</summary>

# [Research Paper 4 Link](https://arxiv.org/pdf/2005.14165)

In 2020 came the real boss called **Language Models are Few-Shot Learners** which was Gpt-3. GPT3 have 175 billion parameter in this paper already mansion it.

When people are using this then it is really giving good result. It can predict next word, it can do number of things like translation, sentiment analysis, answering questions, answering multiple type question, emotional recognaztion. This is huge model 175 billion parameters.

In 2023, The people is not seen kind of language model of this size then two years after GPT3.5 which is become commercially viral everyone.

Now, we are using GPT 4

</details>


<details>
<summary>Zero Shot vs Few shot</summary>

<img width="663" height="350" alt="Screenshot 2025-12-01 at 10 12 03 PM" src="https://github.com/user-attachments/assets/e19f61e2-051f-4ebd-93ca-a26c2d5493bb" />

<img width="663" height="350" alt="Screenshot 2025-12-01 at 10 14 15 PM" src="https://github.com/user-attachments/assets/4e1d57da-40b8-4776-ac3d-81fa89e902d8" />

<img width="663" height="350" alt="Screenshot 2025-12-01 at 10 17 57 PM" src="https://github.com/user-attachments/assets/bcf99ff7-c680-4933-abbc-3c5c4e21a4f1" />

<img width="663" height="350" alt="Screenshot 2025-12-01 at 10 25 00 PM" src="https://github.com/user-attachments/assets/062678fa-9de4-42ae-ab1e-2644e2222370" />

<img width="663" height="350" alt="Screenshot 2025-12-01 at 10 27 17 PM" src="https://github.com/user-attachments/assets/29abff7e-f95c-49f0-91a5-8b1d795824e1" />

GPT4 is few shot learner as well as one shot learner

<img width="663" height="350" alt="Screenshot 2025-12-01 at 10 32 30 PM" src="https://github.com/user-attachments/assets/33d738ca-9ccb-447d-b661-f8ee3d617a86" />

<img width="663" height="350" alt="Screenshot 2025-12-01 at 10 37 36 PM" src="https://github.com/user-attachments/assets/c5c00c8f-0e62-4d61-8137-591519890078" />


<img width="663" height="350" alt="Screenshot 2025-12-01 at 10 47 05 PM" src="https://github.com/user-attachments/assets/052b72f5-328b-4137-80c5-53f86ba1871d" />

<img width="663" height="350" alt="Screenshot 2025-12-01 at 10 50 19 PM" src="https://github.com/user-attachments/assets/d87be39d-4445-472d-ae20-1481c415d8b1" />



</details>

<details>
<summary>GPT Architecture </summary>

<img width="663" height="350" alt="Screenshot 2025-12-01 at 10 53 50 PM" src="https://github.com/user-attachments/assets/0ac733a3-cc9b-49fb-b6d8-cb5e379345f6" />


<img width="663" height="350" alt="Screenshot 2025-12-01 at 10 56 07 PM" src="https://github.com/user-attachments/assets/cfdff853-de62-431c-b4c5-b6778237bcd5" />
</details>

<details>
<summary>How the training process look like</summary>

<img width="663" height="350" alt="Screenshot 2025-12-01 at 11 06 16 PM" src="https://github.com/user-attachments/assets/c8e29f02-343a-4455-b234-2efcf8e11cd4" />

So that is resion called unsuperwised learnig becuase un-label. The next word is label data

<img width="663" height="350" alt="Screenshot 2025-12-01 at 11 11 36 PM" src="https://github.com/user-attachments/assets/f2123d85-3698-4e34-8591-a8238e4f4f52" />

<img width="663" height="350" alt="Screenshot 2025-12-01 at 11 13 31 PM" src="https://github.com/user-attachments/assets/c380fe79-5047-4e33-8bd4-a34f901d302f" />

<img width="663" height="350" alt="Screenshot 2025-12-01 at 11 18 09 PM" src="https://github.com/user-attachments/assets/226ab7f5-47b0-4d13-a78d-e84650eaf1bd" />

<img width="663" height="350" alt="Screenshot 2025-12-01 at 11 20 43 PM" src="https://github.com/user-attachments/assets/87fb7ac8-6b2b-47fb-a6ba-a2b9ca50fc89" />


<img width="663" height="350" alt="Screenshot 2025-12-01 at 11 22 47 PM" src="https://github.com/user-attachments/assets/3b3a4c4c-daf0-4d8d-ae48-5231a6d5dbf6" />

</details>
