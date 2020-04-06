# ClassGroupIncomplete
Represents an incomplete object sometimes returned from the SMHW API.

## Properties
`.client` ([Client](https://github.com/edqx/node-smhw-client/wiki/Client))
The client that initiated the object

`.id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
The ID of the class group.

`.name` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The name of the class group.

`.class_year` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The name of the class year that the class group belongs in.

`.academic_year` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
The ID of the class year that the class group belongs in.

`.imported_via_sims` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
Whether or not the class group has been imported via [Sims](https://www.capita-sims.co.uk/)

`.school_id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
The ID of the school.

`.is_registration_group` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
Whether or not the class group is a registration/form group.

`.incomplete` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
Whether or not the class group is incomplete.

## Methods
### `.complete()`

Complete the class group object.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[ClassGroup](https://github.com/edqx/node-smhw-client/wiki/ClassGroup)>