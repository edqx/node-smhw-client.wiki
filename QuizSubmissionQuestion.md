# QuizSubmissionQuestion
Represents a submitted quiz question.

## Properties
`.client` ([Client](https://github.com/edqx/node-smhw-client/wiki/Client))
The client that initiated the object.

`.id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
The ID of the submitted quiz question.

`.quiz_question_id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
The ID of the quiz question.

`.description` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The description of the submitted quiz question.

`.options` ([Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))>)
An array of options for the question.

`.image` (???)
The image of the question.

`.correct_answer` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The correct answer of the submitted quiz question.

`.attempt1` ([QuizSubmissionAttempt](https://github.com/edqx/node-smhw-client/wiki/QuizSubmissionAttempt))
The first attempt made to answer the submitted quiz question.

`.attempt2` ([QuizSubmissionAttempt](https://github.com/edqx/node-smhw-client/wiki/QuizSubmissionAttempt))
The second attempt made to answer the submitted quiz question.

`.attempt3` ([QuizSubmissionAttempt](https://github.com/edqx/node-smhw-client/wiki/QuizSubmissionAttempt))
The third attempt made to answer the submitted quiz question.

## Methods
### `.setStarted(<attempt>[, date])`
* `attempt` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) Which attempt to start.
* `date` ([Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)) When the attempt was started.

Set a question attempt as started.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[QuizSubmissionQuestion](https://github.com/edqx/node-smhw-client/wiki/QuizSubmissionQuestion)>

### `.submitAnswer(<attempt>, <answer>)`
* `attempt` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) Which attempt to submit an answer to.
* `answer` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) What answer to submit.

Answer a question attempt.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[QuizSubmissionQuestion](https://github.com/edqx/node-smhw-client/wiki/QuizSubmissionQuestion)>