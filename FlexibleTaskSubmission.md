# FlexibleTaskSubmission
Represents a submission to a flexible task assignment.

**Extends [Submission](https://github.com/edqx/node-smhw-client/wiki/Submission)**

## Properties
`.flexible_task_id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
The ID of the flexible task assignment.

`.grading_comment` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The comment for the grade given.

`.completed` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
Whether or not the submission has been completed or not.

`.overdue` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
Whether or not the submission is overdue or not.

`.marked` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
Whether or not the submission has been marked or not.

`.handed_in_timestamp` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
The timestamp when the submission was submitted.

`.has_unread_comments` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
Whether or not the submission has unread comments.

`.version_ids` ([Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)>)
An array of all submission version IDs.

`.current_submission_version_id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
The ID of the current submission version.

## Methods
### `.postComment(<content>)`
* `content` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) The content of the comment to post.

Post a comment to the submission.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[SubmissionComment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SubmissionContent)>