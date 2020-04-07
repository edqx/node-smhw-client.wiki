# Client
Represents a SMHW client.

## Constructor
* `options` ([Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)) The options for the client.
  * keep_heartbeat ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))

## Properties
`.access` ([Access](https://github.com/edqx/node-smhw-client/wiki/Access))
Authorisation information for the client to make authorised requests.

`.student` ([Student](https://github.com/edqx/node-smhw-client/wiki/Student))
The student user that the client represents.

`.user` ([User](https://github.com/edqx/node-smhw-client/wiki/User))
The user that the client represents.

## Methods
### `.stopHeartbeat()`

Stop the client pulsing heartbeat, if available.
Returns nothing.

### `.login(<school_id>, <username>, <password>)`
* `.school_id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) The ID of the school to log onto.
* `.username` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) The username of the user to log onto.
* `.password` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) The password of the user to log onto. (not permanently stored)

Get an authorisation token to make authorised requests, get private user data and get school information.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<`true`>