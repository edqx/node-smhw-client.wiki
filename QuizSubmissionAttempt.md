# QuizSubmissionAttempt
Represents an attempt to answer a submitted quiz question.

## Properties
`.start` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The time when the attempt begun. <sub>[1]</sub>

`.answer` ([String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))
The answer given to the question.

`.correct` ([Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
Whether or not the answer was correct.


***
<sub>[1]</sub> Not timestamp so I don't need to convert back to the original object. To get timestamp: `new Date(.start).getTime()`