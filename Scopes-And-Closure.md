## Understanding Scopes

### Function Primaer
```
function foo() {
  console.log("Welcome foo");
}

//another ways to writing function -> Function Expression
var bar = function() {
  console.log("welcome bar")
}

foo();
bar();
```

### Understanding Scopes and block scoping
* takes a portion of program the where a variable is accessible.
```
var a = 10; 
```

* Javascript create functional block scoping
```
var name = "Ranjan";
if(name === "Ranjan") {
  var department = "Software"; //not creating new scope
}
console.log(name); //working
console.log(department); //working
```

```
var name = "Ranjan";
function allocateDepartment() {
  if(name === "Ranjan") {
    var department = "Software"; //not creating new scope
  }
}
allocateDepartment();
console.log(name); //working
console.log(department); //not working // undefined
```

```
var top = 10;
var inner = 50;

function foo() {
  var inner = 20;
  console.log(inner);
}

foo();
```

```
var name = "ram";

function printGreet(name) {
  console.log("Hello " + name);
}

printGreet('Ranjan');
```

* if we don't write var while creating new variable, it will become global.
* Prevent a varible to become global variable - wrap into a function

```
function myFn() {
  var a = 10;
  var b = 19;
  console.log(a + b)
}

myFn(); this will not create variable in global namespace, but myFn is again added to global namespace.
```

```
(function() { //scope of a and b is related to this block
  var a = 10;
  var b = 19;
  console.log(a + b)
})() // now my function having with a name, called IIFE - Immediate Invoking Function Expression
```

* **Read Vs Write Operation** 
```
var a = 10; //write operation
console.log(a); //read operation

var b;
b = a;
LHS = RHS
Write = Read
```

* Declaration is required
```
console.log(foo); //Reference error
```

```
var foo;
console.log(foo); //Undefined
```

```
foo = 10;
console.log(foo); //10
```

* you can do write operation on undeclared variable, but you can't do read operation on undeclared variable

#### Window Object
* if declared a variable in global scope - it becomes a property of global object
* window is global object
```
console.log(window);
```
```
var myVar = 10;
function myFunc() {
  console.log("My Function");
}
console.log(window);
or
console.log(window.myVar);
or 
console.log(window.myFunc);
```

* global object depends on runtime environment 
  1. for browser - window
  2. for node - global

## Compilation and Interpretation
* two-step that browser does - 
  1. Compilation - not to create intermediate file, just for check for certain things
  2. Interpretation - execute

* compilation step worries about variable declaration
```
var a = 10; //in compilation step just look for var, not for the value
var b = 20; //in compilation step just look for var, not for the value

console.log(a + b);
```
```
var a = 10;  //var declaration 1

function myFun() { //var declaration 2
  var b = 20;  //var declaration 3
  var c = b;  //var declaration 4
  console.log("Hello");
}
```
```
var name = "Ranjan";  //var declaration 1

function myFun(name) { //function declaration2, var declaration 3
  console.log(name);
}
myFun("popo");
```
* Execution step doesn't look for **var** declaration.
* Execution part is for very very small time.
* scope chain - during interpretation, runtime looking for variable name, if it is not found in the same scope, it look 1 level up.

```
var a = 10;
function outer() {
  var b = a;
  console.log(b);
  function inner() {
    var b = 20;
    var c = b;
    console.log(c);
  }
  inner();
}
outer();
```

```
var a = 10;
function outer() {
  var b = a;
  console.log(b);
  function inner() {
    var c = b;
    console.log(c);  //undefined
    var b = 20;
  }
  inner();
}
outer();
```

```
console.log(a); //undefined
var a = 10;
```


### Hoisting

* in compilation pass, all the var declaration is hoisted at the very top of block.
```
a = 10; //write operation
console.log(b); // read operation
c++; //write operation

hoisting

var a;
var b;
var c;

a = 10; // works
console.log(b); // reference error, it read operation
c++; //write operation
```

```
myFn(); //function hoisted at very top, and working

function myFn() {
  console.log("working");
}
```

```
fnA(); //it is not work, at compilation step it undefined, not clear weather it is function or not

var fnA = function() {
  console.log("working");
}
```


### Using strict mode
* normal mode
* Strict mode - in ECMA Script 5, tells interpreter to work in strict mode
```
"use strict";
```

```
myName = "Ranjan"; //it works, create a var in global scope
```

```
"use strict";
myName = "Ranjan"; //reference error, undeclared variable
```

* can be used any section in code:
```
function myCode() {
  "use strict";
  
  var myName = "Ranjan";
}
```


## Closures
* 
```
var a = 10;

function outer() {
  var b = 20;

  function inner() {
     console.log(a);
     console.log(b);
  }
  inner()
}
outer(); //print 10 and 20
```

```
//write using function expression
var a = 10;

function outer() {
  var b = 20;

  var inner = function() {
     console.log(a);
     console.log(b);
  }
  return inner;
}
var innerFn = outer();
innerFn(); //printed 10 and 20, 20 is inner value
```
* when function declaration happen, it remember function as well as their scope, so b has ref
* A function which remeber their scope. weather it is declared inside any function.
```
var a = 10;

function outer() {
  var b = 20;

  var inner = function() {
     a++;
     b++;
     console.log(a);
     console.log(b);
  }
  return inner;
}
var innerFn = outer();
innerFn(); //printed 10 and 20, 20 is inner value

var innerFn2 = outer();
innerFn2(); //printed 11, 21, it means new copy of b is created in different scope.
```

### Closure in callbacks
* javascript is single threaded, doesn't have features like wait, pause
* we using callback for making page responsive
* function comes with javascript engine
```
var a = 10;

//wait for 1 sec

var fn = function() {
  console.log(a);
}

setTimeout(fn, 1000); //run fn() function after 1 sec 
```
* in above example, suppose if we pass the fn function somewhere where a is not known, still it will work - > this is because of closure.
because fn knows about their scope where a is defined.

* Another practical example of closure - Module Pattern
```
var person = {
  "firstName": "Ranjan",
  "lastName": "Kumar",
  "getFirstName": function() {
     return this.firstName; 
   }
  "getLastName": function() {
     return this.lastName; 
   }
};

how to prevent to access directly property of person firstName using . operator
```
* Using Module pattern we can achieve
```
function createPerson() {
  var firstName = "Ranjan"; //this var only access by the function in the same scope
  var lastName = "Kumar";
  var returnObj = {
    "getFirstName": function() {
       return firstName; 
     },
    "getLastName": function() {
       return lastName; 
     },
    "setFirstName": function(fName) {
       return firstName; 
     },
    "setLastName": function(lName) {
       return lastName; 
     }
   };
   return returnObj;
}

var person = createPerson(); //create a copy
console.log(person.getFirstName());

> and using we can not access properties using . operaotr, because those values are now a local variable.

```

### Closure in Async callbacks
```
var i;
for (i =0; i<10; i++) {
  console.log(i);
}
```
```
var i;
var printFn = function() {
  console.log(i);
}
for (i =0; i<10; i++) {
  setTimeout(printFn, 1000);
}

it prints 10 ten times, when setTimeout run, at that time the value of i become 10 because of loop run 10 times, and it prints after 1 sec.
```
* how to prevent this problem, i need various copy of i, here only one copy of i what i have.
```
//using function for creating new scope

var i;

for(i=0; i<10; i++) {
  (function() {
     var currentValOfI = i;
     setTimeout(function() {
       console.log(currentValOfI);
     }, 1000); 
  })(); //IIFE (immediate invoked function expression)
}
```

```
//another way of declaring a variable

var i;

for(i=0; i<10; i++) {
  (function(currentValOfI) {
     setTimeout(function() {
       console.log(currentValOfI);
     }, 1000); 
  })(i); //IIFE (immediate invoked function expression)
}
```

## Conclusion
* understanding scope, function scoping
* IIFE
* read operation / write operation
* problem of global scope
* hoisting
* strict mode
* closure
* Module Pattern
* closure in Aysnc programming