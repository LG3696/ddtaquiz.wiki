## Concept
At the end of the quiz the student will see a feedback similar to the one of the standard quiz, for the questions that were displayed. The feedback can be replaced by an adaptive feedback for subsets of the questions though. This allows a teacher to give more detailed feedback, not only for one question, but for a combination of multiple questions.

Continuing the example of the parabola, a student might not have found the extremum, but was able to find the derivative and the roots of the derivative. In this case the feedback could include an explanation of how to determine the extremum from the roots of the derivative.

## Feedback Block
The teacher can add multiple feedback blocks containing the [condition](https://github.com/LG3696/adaptivequiz/wiki/Condition) under which the block should be shown to a student, the used questions and the text of the feedback. 
If the condition is fullfilled, the feedback block is shown to the student.
Furthermore, a character is assigned to each added question. If this character is used in double square brackets in the feedback text, the standard question feedback will be shown in place of the character.

## Adaptive Mark
When a feedback block is shown, the maximum attainable mark of the first used question in the feedback block needs to be adapted. Otherwise the calculation of the total mark wouldn't occur correct to the student. <br>
The adapted mark is the mark of the first used question substracted by the marks of all following questions in the question uses of the feedback block. It replaces the mark for the first used question and is only shown to the student, not changed in the database.