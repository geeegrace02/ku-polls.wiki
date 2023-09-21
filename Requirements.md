## **User Interface and Functionality**

1. The application must display a list of the most recent poll questions.
2. Polls should be sorted by date, from newest to oldest.
3. Each poll question in the list must be clickable, leading to a detail page.
4. Users should be able to select a poll question from the list and cast their votes.
5. After voting, users must see the total vote count for each choice in the poll.
6. Only authenticated users should have access to certain features, such as creating new polls and accessing the admin interface for poll management.
7. Users should be able to log in and log out of their accounts.
8. A link for "Login" or "Logout" should be shown on web page.


## **Poll Management**
1. The admin interface must allow administrators to manage poll questions and choices (add, edit, delete).
2. Polls must have a publication date, and only be visible on or after that date.
3. Polls must support advanced date handling, allowing for scheduling of publication and expiration dates.


## **Vote Handling**
1. The application must record and track user votes accurately.
2. If a user attempts to vote on the same poll multiple times, they should receive an error message.
3. An authenticated user gets only 1 vote per poll.
4. A user can change their vote on a poll during the voting period, and their new vote replaces the old vote.
5. When a user submits a vote, there should be visual confirmation of their vote, such as a message on the results page.


## **Database and Performance**
1. All poll questions and responses should be stored in a database.
2. The database schema must be optimized to efficiently handle the storage and retrieval of a large number of polls and user responses.
