<img width="773" height="432" alt="Screenshot 2025-11-21 at 8 58 39 AM" src="https://github.com/user-attachments/assets/bfd28411-8e92-4aa9-ac81-85e24f2ceece" />


<img width="773" height="432" alt="Screenshot 2025-11-21 at 9 00 57 AM" src="https://github.com/user-attachments/assets/b9c4dfb3-5f94-4b55-99b6-12b99906bf8d" />

<img width="773" height="432" alt="Screenshot 2025-11-21 at 9 02 54 AM" src="https://github.com/user-attachments/assets/9abaf814-40bc-4fd8-a07d-2ae7a02a6162" />

<img width="773" height="432" alt="Screenshot 2025-11-21 at 9 04 51 AM" src="https://github.com/user-attachments/assets/7962cd90-8381-414b-a04e-48cd959ed2a6" />

<img width="773" height="432" alt="Screenshot 2025-11-21 at 9 07 42 AM" src="https://github.com/user-attachments/assets/8cd8c40f-0069-4d61-9d15-1511f99bb854" />

<img width="772" height="432" alt="Screenshot 2025-11-21 at 9 23 11 AM" src="https://github.com/user-attachments/assets/0d34f4d0-621b-46a7-b70c-a7025627b4bf" />

<img width="772" height="432" alt="Screenshot 2025-11-21 at 9 27 44 AM" src="https://github.com/user-attachments/assets/74453551-9cfb-4276-8828-3745e788e156" />

<img width="772" height="432" alt="Screenshot 2025-11-21 at 9 30 26 AM" src="https://github.com/user-attachments/assets/403fe7d1-cf33-4ffd-8afd-539b5f7b7a07" />

<img width="772" height="432" alt="Screenshot 2025-11-21 at 9 37 43 AM" src="https://github.com/user-attachments/assets/93a58a60-1fa2-457d-9402-5b6d06d34e9e" />


<img width="772" height="432" alt="Screenshot 2025-11-21 at 9 40 11 AM" src="https://github.com/user-attachments/assets/ffa04e9f-a2ea-47f2-8b66-25bbdd4482fc" />

<img width="772" height="432" alt="Screenshot 2025-11-21 at 9 41 15 AM" src="https://github.com/user-attachments/assets/ca55729e-fb8a-4c28-b375-e15a662ee169" />

<img width="772" height="432" alt="Screenshot 2025-11-21 at 9 47 04 AM" src="https://github.com/user-attachments/assets/925d2fa9-0532-4ba5-8f50-524accaed9b4" />

<img width="772" height="432" alt="Screenshot 2025-11-21 at 9 56 24 AM" src="https://github.com/user-attachments/assets/ff77a0c4-ba7b-4ed6-ba2a-43563f422e38" />

## Transformer Research Paper

https://proceedings.neurips.cc/paper_files/paper/2017/file/3f5ee243547dee91fbd053c1c4a845aa-Paper.pdf


<img width="772" height="432" alt="Screenshot 2025-11-21 at 9 58 15 AM" src="https://github.com/user-attachments/assets/236d9b18-9eb3-45cd-9eaf-a138e44f3cc0" />

Now we need to explained step by step

## Step1: Input

    "This is an example" 

    above setence we need to convert into German



## Step2: Preprocess

        after taking input we need to preprocess mean we need to perform tokenization

         Now comming into tokenization. The tokenization is nothing but divide sentence into word. May in world it is 
         containing second form   or thrid form or ing then that will consider seprate token


<img width="772" height="432" alt="Screenshot 2025-11-21 at 10 18 43 AM" src="https://github.com/user-attachments/assets/bfc614b5-0995-4fd1-b2e0-743117e41ee7" />


After break the word then we need to assign unique ID.


## Step3: Encoder

         In we need to producess text encodings used by decoder

         In this approch we are using a concept called **Vector Encoding**

         we need to encode **Semantic encoding** mean "the process of converting sensory information into memory 
         by giving it meaning, or    relating it to what you already know"


         For example : let taking world dog and puppy now we assign random uniqueId to dog and puppy but we need to encode
         information some where the dog and puppy are related each other.

         So we need to represent data some way capture the Semantic meaning that process called **vector embedding**

        Let us take a example


<img width="772" height="432" alt="Screenshot 2025-11-21 at 10 42 57 AM" src="https://github.com/user-attachments/assets/16f68aed-5d74-4bfd-abb0-be8e40f527b3" />

        Here, each of the words converting into 2D vector. king, man, women are relatd to each other 
        same like apple, banana, orange are fruit and football, tenis, golf are related to sport.

        So, king, man, women are more closer in vector same like apple, banana, orange more closuer and football,
        tenis, golf are more closer. 

       Converting these words into such kind of vector formate known as **Vector Encoding**

       In Human life word, there are three dimension 3D. But in mathmetic you can create nth dimension vector.
       For example in chart GPT 12000 Demension are using.


       Another exampple 3D


<img width="772" height="432" alt="Screenshot 2025-11-21 at 3 51 49 PM" src="https://github.com/user-attachments/assets/1c2f924d-6137-435a-b312-9b44892f50c8" />

     Another example

<img width="772" height="432" alt="Screenshot 2025-11-21 at 3 53 35 PM" src="https://github.com/user-attachments/assets/797bb2a4-fbb0-4548-b0ae-cf8d3aa7b60f" />

## Step4: Embedding

      Encoder returns embedding vector as input to decoder


**Note :** while passing data encoder to decoder then At one time one word process according in diagram for 

example we translating "This is an example" in German suppose "This is an" translated "Das est ein" 

Now next word or token is example "Das est ein" is called partial output now it is going to trnaslate example


## Step5: Decoder

     the partial outout text model one by one word at a time

     Now partial output become input for next step

## Step6:

       Input text prepare for decoder
       The job of decoder is doing final translator. Remember along with partial output Decoder also recived Vector embedding 
       from left side of diagram mean from encoder

<img width="772" height="432" alt="Screenshot 2025-11-21 at 6 26 17 PM" src="https://github.com/user-attachments/assets/befbb043-99b3-42c5-b675-b352dc797adf" />

      Now, Decoder work is predict next word by using partial output and Vector embedding

      After predecting next word it is passing next layer

## Step7: Output Layer

    Here prepare output

<img width="773" height="432" alt="Screenshot 2025-11-21 at 6 56 45 PM" src="https://github.com/user-attachments/assets/395d82a8-b064-4107-b60b-b34c5cfca9b9" />

## Step8: Complete Translation


    Finally here Translation is completed for whole sentences


Docoder is like Neural network some time it will do mistake but while trained it then it will do correct transaltion.


Now let me show you Actual Semantic of the Transformer 


<img width="772" height="432" alt="Screenshot 2025-11-21 at 7 30 06 PM" src="https://github.com/user-attachments/assets/826704fb-e7c8-4866-8af1-5a8b01eef86b" />


In above daigram we can see **Feed Forword Layer** which we need are weights and parameter which need to optimzed so that decoder predicts thr German words correctlly. It is very similar to training to Neural Network. So these are 8 step are very importance in the transformer  


<img width="772" height="432" alt="Screenshot 2025-11-21 at 7 40 32 PM" src="https://github.com/user-attachments/assets/6eec82ce-023c-4345-8297-7021b1f702a5" />


## Selt Attention Mechnisum

<img width="772" height="432" alt="Screenshot 2025-11-21 at 7 45 21 PM" src="https://github.com/user-attachments/assets/b4b3edf6-b8c9-43f9-b55b-f050c7b4b748" />

Self-Attention helps the model understand:

“For each word, which other words in the sentence are important for its meaning?”

It allows every word to look at all other words.

🧠 Example Sentence
   
      The cat sat on the mat.

Suppose we want to calculate attention for the word:

      "cat"

1️⃣ Each word becomes vectors

Every word is converted into three vectors:

Query (Q)

Key (K)

Value (V)

You can think:
  
✔ Query: “Whom should I pay attention to?”
✔ Key: “Here is who I am.”
✔ Value: “My meaning/representation.”


2️⃣ Similarity scores (Q × Kᵀ)

The Query vector of “cat” is compared with the Key vector of all words:

         Q_cat × K_the
         Q_cat × K_cat
         Q_cat × K_sat
         Q_cat × K_on
         Q_cat × K_the
         Q_cat × K_mat


Softmax → Attention Weights

Now we apply Softmax so that scores convert into probabilities (weights):


Word        |      Raw     |     Softmax Weight
--          |           -- |    --
the | 1 | 0.05
cat | 5 | 0.50
sat | 4 | 0.30
on | 1 | 0.05
the | 1 | 0.05
mat | 2 | 0.05

  
So the new representation of “cat” includes:

cat pays maximum attention to itself (0.50)

Next most attention is on sat (0.30)

Others are less important

This makes sense because:

✔ “cat” is the subject
✔ “sat” tells what the cat did   

 
<img width="773" height="432" alt="Screenshot 2025-11-21 at 11 25 59 PM" src="https://github.com/user-attachments/assets/5ca70089-fdda-4d07-b703-60ca7df24f09" />

In diagram we can see multiple attention like Multi-attention

<img width="441" height="107" alt="Screenshot 2025-11-21 at 11 32 15 PM" src="https://github.com/user-attachments/assets/725e8651-6064-4c75-bbd1-c097dbf80d75" />


<img width="441" height="107" alt="Screenshot 2025-11-21 at 11 32 15 PM" src="https://github.com/user-attachments/assets/ca86fd64-af4c-4f8c-9b18-5d87a54a0771" />

<img width="772" height="432" alt="Screenshot 2025-11-21 at 11 38 09 PM" src="https://github.com/user-attachments/assets/bf90da03-7b11-4f9f-9f16-dec3e9040729" />

<img width="742" height="200" alt="Screenshot 2025-11-21 at 11 45 44 PM" src="https://github.com/user-attachments/assets/fb10e764-18ec-425b-8452-456da8cce2be" />

<img width="772" height="432" alt="Screenshot 2025-11-22 at 8 17 15 AM" src="https://github.com/user-attachments/assets/b850a23a-9ae6-48ea-846e-8865e88e9a73" />

Compare to GPT ,BERT is very good in Sentiment Analysis becuase it is used Bi-directional

<img width="772" height="198" alt="Screenshot 2025-11-22 at 8 22 33 AM" src="https://github.com/user-attachments/assets/29869ed1-6a26-4f56-a803-7fd88be90df0" />

**Note**: In BERT modle only have Encoder and GPT model having only Decoder


<img width="772" height="200" alt="Screenshot 2025-11-22 at 8 34 47 AM" src="https://github.com/user-attachments/assets/7b2a55ad-dbd8-40fe-9146-c08ff83f0242" />


<img width="772" height="200" alt="Screenshot 2025-11-22 at 8 37 10 AM" src="https://github.com/user-attachments/assets/97d2031e-1eb8-4f6f-a8ac-59d84a77cb19" />

<img width="772" height="412" alt="Screenshot 2025-11-22 at 8 39 54 AM" src="https://github.com/user-attachments/assets/11a20257-2ba7-402f-a11d-e9433d69fc59" />

<img width="772" height="432" alt="Screenshot 2025-11-22 at 8 44 29 AM" src="https://github.com/user-attachments/assets/1a2db211-8b81-41fb-850c-de15affaec0b" />

What is LSTM?

LSTM is a special type of Recurrent Neural Network (RNN) that can remember important information for a long time and forget unimportant information.

It was created to solve the problem of long-term dependency, which normal RNNs fail at due to vanishing gradients.

🧠 Why is LSTM needed?

Normal RNNs have a problem:

       If the gap between cause and effect is large, RNN forgets early information.

### Example:

     The student who won the national competition was given a scholarship.

To understand the word “was given”, the network needs to remember “student”, which appeared long before.

RNN struggles.
LSTM handles this easily.

<img width="872" height="298" alt="Screenshot 2025-11-22 at 8 47 49 AM" src="https://github.com/user-attachments/assets/c3fb9c57-a9b0-4621-ad49-1992c4a2f65d" />



# How does GPT-3 really work


