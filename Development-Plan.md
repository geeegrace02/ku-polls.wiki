## Process

The application follows a four-week iterative development cycle. Each week begins with a review of project plans and requirements, ensuring they are up-to-date. An iteration plan is then created, and work and defects are tracked using a task board and issues.


## Timeline

| Iteration | Features |
|:---------:|----------|
|     1     | Display a list of poll questions. |
|           | Link each poll question to a page displaying the question and choices.|
|           | Enable visitors to vote on poll questions, with votes counted accurately.|
|           | Display total votes for each choice after voting.|
|           | Implement publication dates for polls, making them visible only when appropriate.|
|           | Store poll questions and responses in a database.|
|           | Provide admin interface for adding and modifying polls. |
|     2     | Implement user authentication to differentiate between visitors and authenticated users. |
|           | Ensure that only authenticated users can access the admin interface for managing polls.|
|           | Provide feedback messages to users after they vote on a poll, indicating the success of their vote.|
|           | Display an error message if a user tries to vote on a poll more than once.|
|           | Enhance the display of poll results to visualize the distribution of votes for each choice.|
|           | Implement more advanced date handling for polls, such as allowing polls to be scheduled for future publication and expiration.|
|     3     | Display the user's previous choice when revisiting a poll they've voted on.|
|           | Implement a login and logout system.|
|           | Provide a common header or sidebar with "Login" and "Logout" links on all pages.|
|           | Ensure that authenticated users get only 1 vote per poll.|
|     4     | Add the ability for users to change their vote on a poll during the voting period.|
|           | Implement error handling for users attempting to vote on the same poll multiple times.|
|           | Implement support for advanced date handling, allowing scheduling of poll publication date.|
|           | Further enhance the display of poll results to provide informative visualizations.|
|           | Enforce a one-vote-per-poll rule for authenticated users.|



### Milestones

| Iteration | Milestone |
|:---------:|-----------|
|     1     | Application displays active polls and allows voting. |
|           | Total "votes" for each choice in a poll are shown with persistent results. |
|     2     | User authentication is in place for poll creation and admin access. |
|           | Users receive clear feedback after voting. |
|           | Poll results are displayed using charts or graphs. |
|           | The database can efficiently handle a growing number of polls. |
|     3     | The user's previous choice is displayed when revisiting a poll they've voted on. |
|           | Authentication system with "Login" and "Logout" links is functional. |
|           | Authenticated users are restricted to one vote per poll. |
|     4     | Users can change their vote on a poll during the voting period. |
|           | Enhanced visualizations for poll results are implemented. |
|           | Advanced date handling for polls, including scheduling, is supported. |
|           | Provide error and feedback messages for users. |
|           | User account management with login and logout functionality is added. |
|           | One-vote-per-poll rule is enforced for authenticated users. |



## Technology and Tools

* Python programming language with Django framework.
* GitHub for source code, issue tracking, and automated testing.
* GitHub Wiki for project documentation.
* GitHub Project for backlog, task planning, and iteration work management.
* `PyCharm` for coding.
