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