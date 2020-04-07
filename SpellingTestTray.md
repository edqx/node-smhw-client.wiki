# SpellingTestTray
Represents a spelling test tray

## Properties
`.client` ([Client](https://github.com/edqx/node-smhw-client/wiki/Client))
The client that initiated the object.

`.id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
The ID of the spelling test tray.

`.title` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The title of the spelling test tray.

`.spelling_test_id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
The ID of the spelling test.

`.task_ids` ([Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)>)
An array of tasks for the spelling test tray.

## Methods
### `.getTasks([...ids])`
* `[...ids]` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) A list of all task IDs to retrieve. Leave out to retrieve all.

Get a list of tasks in the tray.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[SpellingTestTrayTask](https://github.com/edqx/node-smhw-client/wiki/SpellingTestTrayTask)>>