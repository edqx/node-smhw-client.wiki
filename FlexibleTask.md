# FlexibleTask
Represents a flexible task assignment.

**Extends [Assignment](https://github.com/edqx/node-smhw-client/wiki/Assignment)**

## Properties
`.marking_scheme_id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
The ID of the marking scheme used.

`.duration` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
How long the task takes to complete.

`.duration_units` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
The units used for `.duration`.

`.submission_type` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The type of submission used.

`.bookstore_content_ids` ([Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)>)
An array of bookstore ids. (???)

## Methods
### `.getOwnSubmission()`

Get your own submission to the assignment.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[FlexibleTaskSubmission](https://github.com/edqx/node-smhw-client/wiki/FlexibleTaskSubmission)>

### `.getSubmissions([...ids])`
* `[...ids]` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) A list of all submission IDs to retrieve. Leave out to retrieve all.

Get a list of submissions to the assignment.
Returns `[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[FlexibleTaskSubmission](https://github.com/edqx/node-smhw-client/wiki/FlexibleTaskSubmission)>>`