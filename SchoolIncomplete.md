# SchoolIncomplete
Represents an incomplete school.

## Properties
`.client` ([Client](https://github.com/edqx/node-smhw-client/wiki/Client))
The client that initiated the object.

`.location` ([Location](https://github.com/edqx/node-smhw-client/wiki/Location))
The location information for the school.

`.id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
The ID of the school.

`.name` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The name of the school.

`.subdomain` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The subdomain of the school.

`.active` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
Whether or not the school is active.

`.colour` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The primary colour of the school.

`.incomplete` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
Whether or not the school object is incomplete.

## Methods
### `.complete()`

Complete the school object.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[School](https://github.com/edqx/node-smhw-client/wiki/School)>

### `.getTeachers()`

Get a list of teachers employed at the school.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[Teacher](https://github.com/edqx/node-smhw-client/wiki/Teacher)>>

### `.getClassYears()`

Get a list of class years at the school.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[ClassYear](https://github.com/edqx/node-smhw-client/wiki/ClassYear)>>

### `.getSubjects()`

Get a list of subjects at the school.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[Subject](https://github.com/edqx/node-smhw-client/wiki/Subject)>>

### `.getClassGroups()`

Get a list of class groups at the school.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[ClassGroup](https://github.com/edqx/node-smhw-client/wiki/ClassGroup)>>

### `.getRegistrationGroups()`

Get a list of registration groups at the school.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[ClassGroup](https://github.com/edqx/node-smhw-client/wiki/ClassGroup)>>

### `.getPrivateInfo()`

Get private information about the school.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[SchoolPrivateInfo](https://github.com/edqx/node-smhw-client/wiki/SchoolPrivateInfo)>
