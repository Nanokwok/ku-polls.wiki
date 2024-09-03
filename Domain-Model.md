## Class Diagram Description for Iteration 1
![image](https://github.com/user-attachments/assets/487b96fb-a2e7-4607-b14c-9f25042b07e0)

## Class Diagram Description for Iteration 3

![image](https://github.com/user-attachments/assets/fd6717f9-7688-4cce-a1b0-204c89570ab6)

### Classes

- **Question**
  - **Attributes:**
    - `question_text: str` - A string representing the text of the question.

- **Choice**
  - **Attributes:**
    - `choice_text: str` - A string representing the text of the choice.

- **Votes**
  - **Attributes:**
    - `amount: int` - An integer representing the number of votes.
    - `choice: choice` - The specific `Choice` that the votes are for.

- **User**
  - **Attributes:**
    - `name: str` - 
    - `password: str` - 

