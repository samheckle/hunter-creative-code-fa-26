# Week 13

## Agenda

1. Final Project Proposal Feedback Session
2. Tutorial: Review
3. Tutorial: Text and External Data
4. In-class work time

## Final Project Proposal Feedback Session

- Clarity: Is their concept clear? How can it be improved?
- Values: What is working for you? What do you find interesting, compelling, unique, striking of the project? What does this project remind you of (projects, aesthetics, media, references, etc)?
- Questions: What are you curious about? Interaction? Implementation? Theme?
- Polish: How would you improve this project? What other visual styles can you offer?

## Tutorial: Review

Any topics to review that would be helpful for your final project?

## Tutorial: Text and External Data

| Term           | Definition                                                                                                                                                                        | Example             |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- |
| string         | a data structure that holds an array of characters ([mdn docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)).                         | `let word = "cat"`  |
| concatenation  | using "+" to add strings together                                                                                                                                                 | `word = word + "!"` |
| string literal | also known as `template literal` or `template string`, using \` (backtick: a symbol on your keyboard shared with ~ key and next to 1) and `${}` to inject variables into a string | `${word}!`          |

You can import any font to p5, and they have a pretty nice blog post about it: https://github.com/processing/p5.js/wiki/Drawing-Text-Using-Web-Fonts

### External Data

We can load in data from files, or other external resources like using APIs. This class won't touch too much on APIs but we can create or find data sources for our own projects. 

Some places to find data sources: 
- https://github.com/dariusk/corpora/
- https://github.com/public-apis/public-apis
- https://tinytools.directory/

We can also manipulate that data using the `loadStrings` function. This is done inside the preload:

```js
let entireString

async function setup(){
	entireText = await loadStrings('myFile.txt')
}
```

We can do any of our string manipulations with the entire text, such as splitting it into an array of words. Because strings are *arrays of characters*, you can do anything on an array inside of a string. 