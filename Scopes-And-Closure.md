## Understanding Scopes

### Function Primaer
```
function foo() {
  console.log("Welcome foo");
}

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

## Closures
