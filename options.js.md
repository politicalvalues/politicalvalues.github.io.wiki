# options.js
A small guide on how to edit the options.js file.

## "var axes"
An array of JSON objects containing a couple small values. You need to have the following format for
every object contained in the array...
```
{
  "key": "<key>",
  "titles":
  {
    "negative": "<negative_title>",
    "positive": "<positive_title>"
  },
  "colors":
  {
    "negative": "<negative_color>",
    "positive": "<positive_color>"
  }
}
```
### Key
The key is what you have to remember while you're editing questions. It's suggested
that you make this something easy to remember so you don't accidentally forget things. That's
really all there is to say about it.
### Titles
Titles can be any string. That's all there is to it. <negative_title> reflects the title of a score
result if it's total combined (positive and negative) values are below zero, whereas <positive_title> reflects
the opposite. These are used in the results section of the quiz and that's about it.
### Colors
Colors are represented as strings. Because these are directly applied to HTML elements, you can use
anything you'd like as a color, including...
- "blue"
- "red"
- "#FFFFFF"
- "#000000"
... or any other CSS-valid color.
## var buttons
Buttons is a JSON object containing all of the buttons, with the default format of...
```
"<button_key>":
{
  "modifier": <modifier_as_number>,
  "color": "<color>",
  "text": "<text>",
  "order": <order>
}
```
### Modifier
The <modifier_as_number> attribute is the number which the the results of the question are
multiplied by to impact the scores. An example of modifiers would be...
- 2: Double results
- 1: Normal results
- 0: Don't change anything (ie neutral / unsure button)
- -1: Invert the results
- -4: Invert the results and quadruple them
### Color
Same as the color attribute in the axes section - any type of string which is CSS-valid.
### Text
The text the button says on it, also as a string.
### Order
Order, as a number, reflects the order the button should be rendered in. The lower the order, the earlier it'll be rendered.