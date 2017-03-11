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

### Read Vs Write Operation


## Compilation and Interpretation

## Closures
