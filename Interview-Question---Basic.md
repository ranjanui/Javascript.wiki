## what are two pillars of javascript?
* 

## What is web worker?

## what is service worker?


## 1. What is BOM?
**Ans.** Browser Object Model - Used to interact with the browser
* Default object of browser is - window
eg: window.alert("hello") or alert("hello")
* we can use a lot of other properties(object) beneath window object - document, history, screen, navigator, location, innerHeight, innerWidth
* it is not the object of javascript, it is created by browser automatically
* imp methods - alert(), confirm(), prompt(), open(), close(), setTimeout()

## What is the difference between Object.is and ===?
* both returns same result for comparing two value except (0, -0), NaN
```
console.log(Object.is(0, -0)); // false
console.log(0 === -0); //true

console.log(Object.is(NaN, NaN)); //true
console.log(NaN === NaN); // false
```

# Most asked Question
[https://www.interviewcake.com/question/python/js-scope?](https://www.interviewcake.com/question/python/js-scope?)
## 1. what would be output of the below program
```
var text = 'outside';
function logIt(){
    console.log(text);
    var text = 'inside';
};
logIt();
```
**Answer** - undefined
* In javascript, variable inside function created new scope, so var text = 'inside' created a new scope inside logIt funciton
* In Javascript, variable decalration is going to be hoisted in current scope, so var text comes before console.log and the program now be look like
```
var text = 'outside';
function logIt(){
    var text;
    console.log(text);
    text = 'inside';
};
logIt();
```
* That is why is logs undefined

## 2. 