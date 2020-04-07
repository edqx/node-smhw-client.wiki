# SpellingTestSubmission
Represents a submission to a spelling test assignment.

**Extends [Submission](https://github.com/edqx/node-smhw-client/wiki/Submission)**

## Properties
`.spelling_test_id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
The ID of the spelling test assignment.

`.task_ids` ([Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)>)
An array of spelling test task IDs.

## Methods
### `.getSubmissionTasks([...ids])`
* `[...ids]` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) A list of all task IDs to retrieve. Leave out to retrieve all.

Get a list of submitted spelling test tasks.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[SpellingTestSubmissionTask](https://github.com/edqx/node-smhw-client/wiki/SpellingTestSubmissionTask)>>

### `.postComment(<content>)`
* `content` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) The content of the comment to post.

Post a comment to the submission.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[SubmissionComment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SubmissionContent)>