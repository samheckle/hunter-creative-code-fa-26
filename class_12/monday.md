# Week 12

## Agenda

1. Final Project Proposal Feedback Session
2. Tutorial: Text and External Data
3. Tutorial: Review
4. In-class work time

---
## Final Project Proposal Feedback Session

In pairs:
- 5 minutes: _without_ talking to the other person, write notes and feedback about their concept and sketch.
    - Clarity: Is their concept clear? How can it be improved?
    - Values: What is working for you? What do you find interesting, compelling, unique, striking of the project? What does this project remind you of (projects, aesthetics, media, references, etc)?
	- Questions: What are you curious about? Interaction? Implementation? Theme?
	- Polish: How would you improve this project? What other visual styles can you offer?
- 3 minutes: Exchange your papers and annotate their notes on your project
- 5 minutes (x2): talk with your partner to share notes, suggestions, questions, other feedback

## Tutorial: Text and External Data

### External Data

We can load in data from files, or other external resources like using APIs. This class won't touch too much on APIs but we can create or find data sources for our own projects. 

Some places to find data sources: 
- https://github.com/dariusk/corpora/
- https://github.com/public-apis/public-apis
- https://tinytools.directory/

We can also manipulate that data using the `loadStrings` function.

```js
let entireString

async function setup(){
	entireText = loadStrings('myFile.txt')
}
```

We can do any of our string manipulations with the entire text, such as splitting it into an array of words. Because strings are *arrays of characters*, you can do anything on an array inside of a string. 

## Tutorial: Review

Add any questions you have about implementation at this point, add to the whiteboard in the Brightspace.

## In-class work time