# SpellingTest
Represents a spelling test assignment.

**Extends [Assignment](https://github.com/edqx/node-smhw-client/wiki/Assignment)**

## Properties
`.random_order` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
Whether or not the quiz questions are to be shown in random order.
`.time_limit` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
How long the user has to answer each question in seconds.

`.language` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The language used in the spelling test.

`.voice_key` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The key of the voice used. (???)

`.question_ids` ([Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)>)
An array of question IDs for the quiz.

## Methods
### `.getOwnSubmission()`

Get your own submission to the assignment.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[QuizSubmission](https://github.com/edqx/node-smhw-client/wiki/QuizSubmission)>

### `.getSubmissions([...ids])`
* `[...ids]` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) A list of all submission IDs to retrieve. Leave out to retrieve all.

Get a list of submissions to the assignment.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[HomeworkSubmission](https://github.com/edqx/node-smhw-client/wiki/HomeworkSubmission)>>

### `.getQuestions([...ids])`
* `[...ids]` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) A list of all question IDs to retrieve. Leave out to retrieve all.

Get a list of questions to the quiz.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[QuizQuestion](https://github.com/edqx/node-smhw-client/wiki/QuizQuestion)>>