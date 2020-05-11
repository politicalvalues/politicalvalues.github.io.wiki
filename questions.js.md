# questions.js
Here's a small guide on modifying the questions.js file. Yet again, there's not really much to say.
## var questions
Questions is an array containing several JSON objects. Each and every JSON object has a couple
required attributes, and some optional ones. The default format for a question is as follows...
```
{
  "question": "<question_text>",
  "description": "<description_text>",
  "effect":
  {
    "<axis1>": <result1>,
    "<axis2>": <result2>
  }
}
```
... where <axis1> and <axis2> refer to axes you've already declared within the options.js file.
### Question
The question's text goes here. Try to keep it short and sweet so it doesn't render poorly.
### Description
The description of the question should go here. It can be a bit longer than the question itself as it won't look horrible
when rendered if it's a little extra long.
### Effect
All of the keys in the effect section should match up with axes you've declared in the options.js file.
The results, as integers, or floats, or really whatever you want, modify the user's scores, which are then, later,
used in the results section.