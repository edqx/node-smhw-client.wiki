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
* `school_id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) The ID of the school to log into.
* `username` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) The username of the user to log into.
* `password` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) The password of the user to log into. (not permanently stored)

Get an authorisation token to make authorised requests, get private user data and get school information.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<`true`>

### `.getTodo()`

Get a list of tasks todo.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[Task](https://github.com/edqx/node-smhw-client/wiki/Task)>>

### `.getHomework(<id>)`
* `id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) ID of the homework to retrieve.

Get a homework by ID.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Homework](https://github.com/edqx/node-smhw-client/wiki/Homework)>

### `.getQuiz(<id>)`
* `id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) ID of the quiz to retrieve.

Get a quiz by ID.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Quiz](https://github.com/edqx/node-smhw-client/wiki/Quiz)>

### `.getFlexibleTask(<id>)`
* `id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) ID of the flexible task to retrieve. 

Get a flexible task by ID.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[FlexibleTask](https://github.com/edqx/node-smhw-client/wiki/FlexibleTask)>

### `.getSpellingTest(<id>)`
* `id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) ID of the spelling test to retrieve.

Get a spelling test by ID.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[SpellingTest](https://github.com/edqx/node-smhw-client/wiki/SpellingTest)>

### `.getHomeworkSubmission(<id>)`
* `id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) ID of the homework submission to retrieve.

Get a homework submission by ID.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[HomeworkSubmission](https://github.com/edqx/node-smhw-client/wiki/HomeworkSubmission)>

### `.getQuizSubmission(<id>)`
* `id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) ID of the quiz submission to retrieve.

Get a quiz submission by ID.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[QuizSubmission](https://github.com/edqx/node-smhw-client/wiki/QuizSubmission)>

### `.getFlexibleTaskSubmission(<id>)`
* `id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) ID of the flexible task submission to retrieve.

Get a flexible task submission by ID.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[FlexibleTaskSubmission](https://github.com/edqx/node-smhw-client/wiki/FlexibleTaskSubmission)>

### `.getSpellingTestSubmission(<id>)`
* `id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) ID of the spelling test submission to retrieve.

Get a spelling test submission by ID.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[SpellingTestSubmission](https://github.com/edqx/node-smhw-client/wiki/SpellingTestSubmission)>

### `.getTeacher(<id>)`
* `id` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)) ID of the teacher to retrieve.

Get a teacher by ID.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Teacher](https://github.com/edqx/node-smhw-client/wiki/Teacher)>

### `.getSubmissionMethods()`

Get a list of submission methods.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[SubmissionMethod](https://github.com/edqx/node-smhw-client/wiki/SubmissionMethod)>>

### `.searchSchools(<term>[, options])`
* `term` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)) The term to search.
* `options` ([Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)) The options to include for the search.
  * `limit` ([Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))

Search schools on SMHW.
Returns [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)<[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[Schoolincomplete](https://github.com/edqx/node-smhw-client/wiki/SchoolIncomplete)>>