
# BPE is used in all morden LLM

<img width="761" height="284" alt="Screenshot 2025-12-04 at 1 09 58 AM" src="https://github.com/user-attachments/assets/28fca884-f508-4649-b2db-7bf3bff6daa1" />

<details>
<summary>Word Based Tokenizer Algo</summary>

 ## Word Based Tokenizer Algo

In work based tokenizer every is a token


<img width="761" height="284" alt="Screenshot 2025-12-08 at 1 19 35 PM" src="https://github.com/user-attachments/assets/9a1db654-afdf-4358-befe-26cc5737a8e0" />

### Another Problem in work based tokenizer

        Let say boy and boys two word in the vocabulary each word have diff token. The problem is that thease word are very similar but
        while doing the tokenization similary is not capture. If you think about boys the root word is boy idealy both word are very
        similar to each other but this tokenization they are created diff token that similarity is not capture.



</details>

<details>
<summary>Character Based Tokenizer Algo</summary>


## Character Based Tokenizer Algo

     This is also very popular tokenizer. Here insted of every word have token we are consider every character.
     In this case vocabulary size is very small.


<img width="761" height="350" alt="Screenshot 2025-12-08 at 1 38 15 PM" src="https://github.com/user-attachments/assets/925e6ef2-c56b-4910-8708-cc6918bbec17" />

<img width="761" height="350" alt="Screenshot 2025-12-08 at 1 41 54 PM" src="https://github.com/user-attachments/assets/e8b3a229-1d11-4a6c-add6-558f3a7dce6a" />
</details>

<details>
<summary>Sub-Word Based Tokenizer Algo</summary>

## Sub-Word Based Tokenizer Algo
      
       Byte Pair Encoding is using Sub-Word Based Tokenizer


<img width="761" height="350" alt="Screenshot 2025-12-08 at 1 56 39 PM" src="https://github.com/user-attachments/assets/aeca3f61-a991-459b-914a-4c1309da6c0a" />

<img width="761" height="350" alt="Screenshot 2025-12-08 at 2 04 51 PM" src="https://github.com/user-attachments/assets/b7a6de8c-0e7b-49a9-866d-39873e3653ad" />

</details>

<details>
<summary>BPE Algo</summary>

<img width="671" height="350" alt="Screenshot 2025-12-08 at 2 28 57 PM" src="https://github.com/user-attachments/assets/0b32d05a-e82d-4e52-a101-c6c03f23a5cd" />


<img width="671" height="350" alt="Screenshot 2025-12-08 at 2 31 46 PM" src="https://github.com/user-attachments/assets/a85558c7-6ac9-4b8a-9172-0d5460870c4e" />


<img width="761" height="233" alt="Screenshot 2025-12-12 at 12 02 39 PM" src="https://github.com/user-attachments/assets/31caff63-fe11-4f3e-b0fd-1964a94149e4" />

<img width="761" height="233" alt="Screenshot 2025-12-12 at 12 04 29 PM" src="https://github.com/user-attachments/assets/6e442f7b-dd42-4406-a1f2-f6f1b436c094" />
</details>

<details>
<summary>Let us create a example</summary>

              Here word how many time occure like old 7 times and older 3 etc.

<img width="761" height="230" alt="Screenshot 2025-12-12 at 12 42 16 PM" src="https://github.com/user-attachments/assets/3b98a91b-e7d1-4398-b53e-5fc74df8401f" />

<img width="761" height="230" alt="Screenshot 2025-12-12 at 12 44 54 PM" src="https://github.com/user-attachments/assets/703540f2-58c9-41dc-bbc6-93c80fc05ceb" />

         Now, we are going to spilt the word into indivisual charecter

<img width="446" height="280" alt="Screenshot 2025-12-12 at 12 47 16 PM" src="https://github.com/user-attachments/assets/86068d23-7c7b-4ce0-8596-f1ef5536c6af" />

<img width="761" height="230" alt="Screenshot 2025-12-12 at 12 58 21 PM" src="https://github.com/user-attachments/assets/376cfd77-74d2-458d-996d-aa3c8bfb499d" />



       Now, we can see there are 12 token

## Iteration 1 :

             Now we are checking piaring which come more fequencally 'e' is coming 16 then it's pair es then es is coming 13 times
             Becouse 9 times in finest and 4 times in lowest then 9+4=13

             Hence, we will add one new entry in frequency table and we will subtact in 'e' and 's'


<img width="446" height="280" alt="Screenshot 2025-12-12 at 4 32 51 PM" src="https://github.com/user-attachments/assets/b117acdf-e42a-4927-b98d-6a7341553324" />

## Iteration 2 :

            Now we are checking 'est' most common token 9 times in finest and 4 times in lowest then 9+4=13. SO we will add new
            entry and we are going subtract form 'es'
  
         
<img width="426" height="280" alt="Screenshot 2025-12-12 at 5 13 57 PM" src="https://github.com/user-attachments/assets/7510874d-0c71-4e6c-ba9a-a27724f74bab" />

## Iteration 3 :

                  Now, we are checking 'est</w>' is 13 times


<img width="649" height="280" alt="Screenshot 2025-12-12 at 5 41 43 PM" src="https://github.com/user-attachments/assets/07a9bbcb-8ac8-41d9-9de4-daa864861ec5" />

        </w> is denoting this is ending sequence

## Iteration 4 :

           'o' and 'l' pair come 1o times


<img width="432" height="280" alt="Screenshot 2025-12-12 at 5 57 05 PM" src="https://github.com/user-attachments/assets/98c8ea8c-82c7-4b98-87de-17108ffb9960" />

## Iteration 5 :

<img width="430" height="280" alt="Screenshot 2025-12-12 at 7 09 25 PM" src="https://github.com/user-attachments/assets/fa153ee0-a7d6-4ae3-89d9-3eff16fd832b" />

<img width="671" height="230" alt="Screenshot 2025-12-12 at 7 14 18 PM" src="https://github.com/user-attachments/assets/a96d4cf2-dedf-4a8f-a327-154b4ce6f1fb" />

Let us reomved zero fequency 

<img width="411" height="280" alt="Screenshot 2025-12-12 at 7 19 00 PM" src="https://github.com/user-attachments/assets/7bcf3bd8-a1fd-4904-9f94-8f07edeb4c43" />


## Final fequency table
<img width="411" height="280" alt="Screenshot 2025-12-12 at 7 20 42 PM" src="https://github.com/user-attachments/assets/9547394e-2bf7-4fd0-83ed-14b5564ff158" />

</details>


### Now question is when we stop the merging or iteration. So we need to specified creiteria. 

    The stoping creiteria can either be the token count or the number of iteration.   
    In GPT-2 and GPT-3 using BPE algo



Btye pair encoding is solved out of vocabulary problem


Let us start coding for this we are using **tiktoken lib**



