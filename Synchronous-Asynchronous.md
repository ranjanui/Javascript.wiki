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