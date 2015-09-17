### Aim

Users can login and practice interview questions for companies. There answers can be upvoted/downvoted by other users. Users can optionally add comments and suggest edits to the answer.

### Working
* In the home screen after selecting company and position, along with begin test and quick test a third option to practice would be shown
* On clicking practice, user will be taken to a page where a question with few or no existing answers will be shown.
* User can skip and move to next question or answer the question or upvote/downvote a question. The user's progress is saved so he can practice from where he had left
* When upvotes are significant for an answer it will be deemed as answered and not shown to the user
* Alternatively a moderator can accept a answer and close the discussion
* The questions are fetched in order, meaning everyone will see the same question for a company / position. This ensures we get the answers quick
* Alternatively we can add difficulty and enable tagging questions.

### Database
* The accepted solutions will be added to a new table practice_questions
* The questions will be pulled from the table raw_practice_questions.

### DataFlow
* New questions meant for practice can be added to the table raw_practice_questions
* If moderators can't find answer for raw_questions, they can edit the question and push it to raw_practice_questions
* practice_questions still has to be accepted by a moderator to be added to questions table
* Each user will be assigned to one of the two divisions and all practice questions and questions in general will be assigned to one of the two divisions. If a question is added directly by the moderator it is added to both the divisions. If a question is added via practice questions it is added to the division it was not in the practice mode.

### Database Design
#### Raw Practice Question (Only important fields)
+ Company Name
+ Position Name
+ Question
+ Division (1/2)
+ Answer
+ Comments
+ Reputation
+ Difficulty

#### Practice Question
+ Company Name
+ Position Name
+ Question
+ Division (1/2)
+ difficulty
