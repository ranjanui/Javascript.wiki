## What is Pattern
* A pattern is reusable solution that can be apply to a commonly occuring problem.
* 3 Main Benefits: 
  1. Patterns are proven solutions
  2. Patterns can be easily reusable
  3. Patterns can be expressive

* Other advantages
  4. Reusing pattern can assist in preventing minor issues that can cause a major problem in applicaiton development process.
  5. Patterns can provide generalized solutions that can be documented in a fashion that doesn't require them to tide to a particular problems
  6. Cretain pattern can actually decrease the file size footprint of our code by avoiding repeatition.
  7. Patterns adds developers vocabulary that makes communication easier
  8. 

## Pattern - ity test, Proto Patterns and Rules of Three

## Structure of a Design Pattern


## Singleton
* Ensure a class has only one instance
* The Singleton Pattern limits the number of instances of a particular object to just one. This single instance is called the singleton.
* Singletons are useful in situations where system-wide actions need to be coordinated from a single central place. An example is a database connection pool. The pool manages the creation, destruction, and lifetime of all database connections for the entire application ensuring that no connections are 'lost'.
* Singletons reduce the need for global variables which is particularly important in JavaScript because it limits namespace pollution and associated risk of name collisions.
* Several other patterns, such as, Factory, Prototype, and Façade are frequently implemented as Singletons when only one instance is needed.
* implemented as an immediate anonymous function.
* The getInstance method is Singleton's gatekeeper. It returns the one and only instance of the object while maintaining a private reference to it which is not accessible to the outside world.
* The getInstance method demonstrates another design pattern called Lazy Load. Lazy Load checks if an instance has already been created; if not, it creates one and stores it for future reference. All subsequent calls will receive the stored instance. Lazy loading is a CPU and memory saving technique by creating objects only when absolutely necessary.

```
var mySingleton = (function() {
  //instance store a reference to a singleton
  var instance;
  
  function init() {
    function privateMethod() {
      console.log('I am private');
    }

    var privateVariable = "I am also private";
    var privateRandomNumber = Math.random();

    return {
      publicMethod: function() {
        console.log('public method');
      },
      publicProperty: 'I am public property',
      getRandomNumber: function() {
        return privateRandomNumber;
      } 
    }
  }
  
  return {
    getInstance: function() {
      if(!instance) {
        instance = init();
      }
      return instance;
    }
  }

})();


var singleA = mySingleton.getInstance();
var singleB = mySingleton.getInstance();

console.log(singleA);
console.log(singleB);
console.log(singleA.getRandomNumber() === singleB.getRandomNumber());
```