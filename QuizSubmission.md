# QuizSubmission
Represents a submission to a quiz assignment.

**Extends [Submission](https://github.com/edqx/node-smhw-client/wiki/Submission)**

## Properties
`.quiz_id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
The ID of the homework task.

`.question_ids` ([Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)>)
An array of submitted quiz question IDs.

## Methods
### `.postComment(<content>)`
* `content` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) The content of the comment to post.

Post a comment to the submission.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[SubmissionComment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SubmissionContent)>
### `.postComment(<content>)`
* `content` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) The content of the comment to post.

Post a comment to the submission.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[SubmissionComment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SubmissionContent)>