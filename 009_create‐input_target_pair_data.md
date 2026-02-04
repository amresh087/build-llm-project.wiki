# Create input target(output) pair 


             The last step before we create vector embedding is to create input target pair


<img width="589" height="320" alt="Screenshot 2025-12-14 at 6 23 51 AM" src="https://github.com/user-attachments/assets/31a317dc-f66e-4a43-9eab-eb966d203cb0" />


     Here next word is output in every iteration previous output added in input. It is also called unsuperwise learning becuase here 
     we are not do special leveling. This is also called auto-regrative.
     while 



## Now let us start code

 I have write code for context and input, output


## Now we need Implement Data Loader

        https://docs.pytorch.org/tutorials/beginner/basics/data_tutorial.html

 Before we implement it first we need to understand and visualzation 

<img width="508" height="175" alt="Screenshot 2026-01-05 at 8 07 26 PM" src="https://github.com/user-attachments/assets/8f2f9336-d403-46ed-aa0f-7e00fa15ea1a" />

              Now we are taking context size=4

<img width="508" height="320" alt="Screenshot 2026-02-04 at 10 56 38 PM" src="https://github.com/user-attachments/assets/4d655ec7-fe10-4a14-8c40-eff89818b78f" />


<img width="508" height="320" alt="Screenshot 2026-02-04 at 10 59 43 PM" src="https://github.com/user-attachments/assets/ce6c8272-b8b2-4f5a-86d7-df2ecf656962" />


<img width="508" height="142" alt="Screenshot 2026-02-04 at 11 04 01 PM" src="https://github.com/user-attachments/assets/4a718116-9944-4549-b322-2b82b5734b7e" />


