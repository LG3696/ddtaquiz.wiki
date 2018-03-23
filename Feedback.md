## Concept
The feedback of the Adaptive Quiz extends the standard feedback. 
The teacher can add feedback blocks containing the [condition](https://github.com/LG3696/adaptivequiz/wiki/Condition), the text of the feedback and the questions that should be shown.

## Feedback Block
As described above, a feedback block contains the condition under which the block should be shown to a student, the questions and the text of the feedback. <br>
The feedback block is only shown to a student if the condition is fullfilled. <br>
A character is assigned to each added question. If this character is used in double square brackets in the feedback text, the standard question feedback will be shown in place of the character.

## Adaptive Mark
When a feedback block is shown, the maximum attainable mark of the first used question in the feedback block needs to be adapted. Otherwise the calculation of the total mark wouldn't occur correct to the student. <br>
The adapted mark is the mark of the first used question substracted by the marks of all following questions in the question uses of the feedback block. It replaces the mark for the first used question and is only shown to the student, not changed in the database.