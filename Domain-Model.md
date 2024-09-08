## Class Diagram Description for Iteration 1
![image](https://github.com/user-attachments/assets/487b96fb-a2e7-4607-b14c-9f25042b07e0)

## Class Diagram Description for Iteration 3

![image](https://github.com/user-attachments/assets/a80cabfa-3cce-4f47-9281-27ab0da06c28)

# Domain Model: Question, Choice, and Vote

## Reason for the New Model

Added the `Vote` model to make the voting system more flexible and allow us to:
- **Track who voted** Now we know which user voted for which choice.
- **Dynamic vote counting** Instead of keeping a static vote count, we can calculate how many votes a choice has by counting `Vote` records.
- **Prevent multiple votes** We can easily prevent users from voting more than once on the same question.

By creating a separate `Vote` model, we make it easier to manage votes and handle complex situations in the future.



