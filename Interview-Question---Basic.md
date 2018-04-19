1. What would be the output?
```
const arr = [10, 12, 15, 21];
for (var i = 0; i < arr.length; i++) {
  setTimeout(function() {
    console.log('Index: ' + i + ', element: ' + arr[i]);
  }, 3000);
}
```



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

## Best Interview Collections
* [http://www.thatjsdude.com/interview/js2.html](http://www.thatjsdude.com/interview/js2.html)
* [https://www.sitepoint.com/5-typical-javascript-interview-exercises/](https://www.sitepoint.com/5-typical-javascript-interview-exercises/)
* [http://career.guru99.com/top-85-javascript-interview-questions/](http://career.guru99.com/top-85-javascript-interview-questions/)
* [https://www.codementor.io/nihantanu/21-essential-javascript-tech-interview-practice-questions-answers-du107p62z](https://www.codementor.io/nihantanu/21-essential-javascript-tech-interview-practice-questions-answers-du107p62z)
* [https://www.javatpoint.com/javascript-interview-questions](https://www.javatpoint.com/javascript-interview-questions)
* [http://www.careerride.com/Interview-Questions-JavaScript.aspx](http://www.careerride.com/Interview-Questions-JavaScript.aspx)
* [https://www.toptal.com/javascript/interview-questions](https://www.toptal.com/javascript/interview-questions)
* [https://www.doppnet.com/10-advanced-javascript-interview-questions.html](https://www.doppnet.com/10-advanced-javascript-interview-questions.html)
* [https://stackoverflow.com/questions/2492123/pro-javascript-programmer-interview-questions-with-answers](https://stackoverflow.com/questions/2492123/pro-javascript-programmer-interview-questions-with-answers)
* [https://github.com/nishant8BITS/123-Essential-JavaScript-Interview-Question](https://github.com/nishant8BITS/123-Essential-JavaScript-Interview-Question)
* [http://www.webgranth.com/javascript-interview-questions-answers-basic-advanced](http://www.webgranth.com/javascript-interview-questions-answers-basic-advanced)
* [https://github.com/h5bp/Front-end-Developer-Interview-Questions#general-questions](https://github.com/h5bp/Front-end-Developer-Interview-Questions#general-questions)
* [https://github.com/MaximAbramchuck/awesome-interview-questions](https://github.com/MaximAbramchuck/awesome-interview-questions)
* [https://github.com/khan4019/front-end-Interview-Questions#javascript-algorithm-beginners-level](https://github.com/khan4019/front-end-Interview-Questions#javascript-algorithm-beginners-level)
* [https://github.com/andyshora/front-end-interview-questions](https://github.com/andyshora/front-end-interview-questions)
* 


# Coding Interview
* basically asked from few topics - Event Delegation, Closure inside a loop, 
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