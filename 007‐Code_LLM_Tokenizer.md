
<img width="750" height="328" alt="Screenshot 2025-12-02 at 5 51 37 PM" src="https://github.com/user-attachments/assets/ae90e24c-1c5c-4093-acdc-98f668f35e11" />


<img width="750" height="328" alt="Screenshot 2025-12-02 at 5 53 46 PM" src="https://github.com/user-attachments/assets/fe0010cb-5901-45c1-8e10-fe27f7250b79" />


<img width="750" height="328" alt="Screenshot 2025-12-02 at 5 58 01 PM" src="https://github.com/user-attachments/assets/90c758ae-c810-49e9-b556-d94baddbc5cb" />


How can best split test to obtained the list of the tokens. For this we can use Python regular expression.

<img width="750" height="328" alt="Screenshot 2025-12-02 at 8 39 02 PM" src="https://github.com/user-attachments/assets/6da6afdc-01c7-4c65-81b8-703dcdd65e24" />


<img width="750" height="328" alt="Screenshot 2025-12-02 at 9 32 15 PM" src="https://github.com/user-attachments/assets/3ca54d66-c7cf-4518-88f1-ea85a8944dc1" />

# Special Context Token

it very useful concept becuase you thik there are some text is not present in vocalary then it will give error. For handling this issue.
So, for this we are adding one token unknown. **|unk|** mean if token is unknow then we will use this token.

<img width="750" height="328" alt="Screenshot 2025-12-03 at 9 26 40 PM" src="https://github.com/user-attachments/assets/7562eefb-6cb7-4c7b-919f-9a873930b3ea" />

Same like one another token **|endoftext|** it is use suppose we are loading multiple books then one book content end then we will add **|endoftext|** then another book content will start

<img width="750" height="328" alt="Screenshot 2025-12-03 at 9 28 49 PM" src="https://github.com/user-attachments/assets/4d9dfb9d-2b41-4381-a019-d998d9a8ecba" />

<img width="750" height="328" alt="Screenshot 2025-12-03 at 9 33 16 PM" src="https://github.com/user-attachments/assets/b2c3fd02-0fec-4ffe-b67a-161b37c8209c" />



