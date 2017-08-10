[https://stackoverflow.com/questions/14220321/how-do-i-return-the-response-from-an-asynchronous-call/16825593#16825593](https://stackoverflow.com/questions/14220321/how-do-i-return-the-response-from-an-asynchronous-call/16825593#16825593)
# Synchronous
```
function findItem() {
    var item;
    while(item_not_found) {
        // search
    }
    return item;
}

var item = findItem();

// Do something with item
doSomethingElse();
```
* Even though findItem might take a long time to execute, any code coming after var item = findItem(); has to wait until the function returns the result.

# Asynchronous
```
findItem(function(item) {
    // Do something with item
});
doSomethingElse();
```
* Instead of waiting for the response, the execution continues immediately and the statement after the Ajax call is executed. To get the response eventually, you provide a function to be called once the response was received, a callback (notice something? call back ?). Any statement coming after that call is executed before the callback is called.
* It is not recommended to use synchronous counterpart of aync operation eg: ajax
* Use one of the below solutions:
1. Promises with Async/await(ES2017+)
2. callback (used in node)
3. Promises with then (ES2015+)

* ES5 did not have promises. Libraries like jQuery or Angular had their own custom and non-standard promise implementations.
* Popular Promise implementations for use with ES5 are Bluebird (which is compatible with the ES6 standard) and Q (which was not originally compatible with the ES6 standard- though seems to be moving that direction) and RSVP.
* Neither are actual polyfills in that they don't get out of the way if native promises are present because they add additional features.

## Promise
```
var myPromise = new Promise(function(resolve, reject) {
  if(val) {
    resolve(val);
  } else {
    reject()
  }
})

myPromise.then(function(val) {
  console.log(val)
}).catch(function(err) {
  console.log(err)
})
```

## Callbacks
* 


## Bluebird
* turn callback to promise
* consolidate multiple functions/promises
* has additional method for promise
* Bluebird.Promisify
* Promise.all()
* .spread
* .map
* .mapSeries
* .each
* .reduce
* 

```
const Promise = require('bluebird');
Promise.delay(200).delay(200).then(function() {console.log('working after delay')});
```
* [http://ricostacruz.com/cheatsheets/bluebird.html](http://ricostacruz.com/cheatsheets/bluebird.html)
* [https://runnable.com/blog/bluebird-in-the-wild-advanced-promise-based](https://runnable.com/blog/bluebird-in-the-wild-advanced-promise-based)