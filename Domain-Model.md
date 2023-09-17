# Domain Model

![Iteration 3 Domain Model](https://github.com/geeegrace02/ku-polls/blob/iteration3/Iteration3.drawio.png)

1. ### **User (django.contrib.auth User)**

_Attributes:_

* `username: str`
* `password: str (hash)`
* `first_name: str`
* `... (Other user attributes)`


_Description:_

The User class is provided by Django's authentication system and represents registered users of the application. It includes attributes such as `username`,` password`, and `first_name`.



2. ### **Vote**

_Attributes:_

* `user: User`
* `choice: Choice`

_Description:_

The Vote class represents a user's vote for a specific choice in a poll. It establishes a relationship between a `User` and a `Choice.`


3. ### **Choice**

_Attributes:_

* `choice_text: str`
* `question: Question`
* `votes: int`

_Description:_

The Choice class represents an option within a poll question. It includes attributes like `choice_text`, `question`, and `votes` to keep track of the text of the choice, the associated question, and the number of votes it has received.


4. ### **Question**

_Attributes:_

* `question_text: str`
* `choice_set: Set[Choice]`

_Description:_

The Question class represents a poll question. It contains attributes like `question_text`, which stores the text of the `question`, and `choice_set`, which is a set of choices associated with the question.




## **Explanation**

* In this iteration introduced the Vote class to represent user votes for choices in polls.
* Each Vote is associated with a User and a Choice, establishing the relationship between users and their votes.
* The Choice class is extended with a votes attribute to track the number of votes each choice receives.
* The Question class remains central and contains a set of choices (choice_set), which allows multiple choices to be associated with each question.
* The User class represents registered users and is provided by Django's authentication system.
* Advanced date handling for polls has been introduced, but it is not explicitly represented in the class diagram.