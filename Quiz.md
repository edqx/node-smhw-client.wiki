# Quiz
Represents a quiz assignment.

**Extends [Assignment](https://github.com/edqx/node-smhw-client/wiki/Assignment)**

## Properties
`.random_order` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
Whether or not the quiz questions are to be shown in random order.

`.time_limit` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
How long the user has to answer each question in seconds.

`.completed` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
Whether or not the the quiz has been completed.

`.answered_by_students` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
Whether or not the quiz is to be answered by students.

`.question_ids` ([Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)>)
An array of question IDs for the quiz.

## Methods
### `.getOwnSubmission()`

Get your own submission to the assignment.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[QuizSubmission](https://github.com/edqx/node-smhw-client/wiki/QuizSubmission)>

### `.getSubmissions([...ids])`
* `[...ids]` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) A list of all submission IDs to retrieve. Leave out to retrieve all.

Get a list of submissions to the assignment.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[QuizSubmission](https://github.com/edqx/node-smhw-client/wiki/QuizSubmission)>>

### `.getQuestions([...ids])`
* `[...ids]` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) A list of all question IDs to retrieve. Leave out to retrieve all.

Get a list of questions to the quiz.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[QuizQuestion](https://github.com/edqx/node-smhw-client/wiki/QuizQuestion)>>