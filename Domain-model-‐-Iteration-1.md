## Class Diagram Description for Iteration 1

![image](https://github.com/user-attachments/assets/487b96fb-a2e7-4607-b14c-9f25042b07e0)

### Classes

- **Question**
  - **Attributes:**
    - `question_text: str` - A string representing the text of the question.
  - **Associations:**
    - **Choices (1 to many)**: A `Question` can have one or more `Choices`.

- **Choice**
  - **Attributes:**
    - `choice_text: str` - A string representing the text of the choice.
  - **Associations:**
    - **Question (many to 1)**: A `Choice` is associated with exactly one `Question`.
    - **Votes (1 to many)**: A `Choice` can collect multiple `Votes`.

- **Votes**
  - **Attributes:**
    - `amount: int` - An integer representing the number of votes.
    - `choice: choice` - The specific `Choice` that the votes are for.
  - **Associations:**
    - **Choice (many to 1)**: A `Vote` is associated with exactly one `Choice`.

### Relationships

- A `Question` is associated with one or more `Choices`.
- Each `Choice` is a response to a single `Question`.
- Each `Choice` can collect zero or more `Votes`.
- Each `Vote` is associated with a specific `Choice`.
