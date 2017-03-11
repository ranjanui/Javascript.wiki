# Advance Javascript

## 1. Introduction to Javascript
* Pre - fundamental of other languages - basic construct
* coming from family of - c language - share similar syntax

### what is Javascript?
* Definition: JS - a lightweight, interpreted, object-oriented language with first-class function and is best known as the scripting language for web pages, but it's used in many non-browser environments as well.
* Lightweight - small memory footprint, easy to implement
* interpreted - no compilation happen
* Object oriented - modeled your code around object
* First-class function - function can be used as a variable - function can be assigned to variables
* Scripting Language - Instruction is written for runtime environment - executes various commands- list of command taken into a file - script, environment may be - web browser


### Why Learn it?
* Client side web development
  1. Native Javascript
  2. Jquery
  3. Angular, React, Ember etc
* Server side development
  1. Nodejs
  2. Expressjs
* Browser Extension
* Desktop application
* Mobile application
* IOT application

### History of the language
* Most hated language - Most loved language - Javascript
* Created with certain reason in mind so having design around that reason
* Brendan Eich at Netscape - early it is called livescript - people called it javascript
* created in 10 days - some mistakes still in language
* design goal - easy to use 
* forgiving language - makes assumption and forgive your mistakes
* Netscape standardized by committee ECMA.
* current version ES6 but may not support all features in any browser

### Development Environment
* A web browser
* a notepad
or 
* IDE

### Heads-up on some problem

### Variable Declaration
* Container for value
```
var val = 42; //dont have information about type of values
or
var val; //declares
val = 42; //assign values
```
* **Primitive Types**
  1. Number - double precision 64-bit format IEEE 754 values - no Integers 
  2. String - sequence of Unicode character - 64bit 
  3. Boolean - true / false
  4. undefined - whole type system has value undefined in case of undefined type
  5. null - 
  6. Symbol(ES6) - 

* colors of types in console shown in different color
```
var a = 10;
a is variable of type number - false
a is variable that holds a value of type number - true

cause
a = "ranjan";

so it a loose typing language
```

* same variable can be assigned to different value.
```
var val; //declaration //val is undefined now
val = 42; definition
```

* **Undefined vs null**: both are non-value
  1. if not answer a question - undefined - empty form field - forgot to answer
  2. if provides an answer that is not applicable - null - there is value null - intentionally put non-value
  eg: middle name in a form

* Variable and value can be interrogated(identify what type of variable is) - using **typeof**
```
var a = 10;
console.log(typeof a);

a = null;
console.log(typeof a); //object //bug in javascript still exist
```

### Type Coercion and === operator
* when operands of an operator have different types, one of them is automatically converted to equivalent type to perform that operation
* Javascript is flexible with typing
* Values of all types have an associated boolean value.(don't need boolean for check a condition)
* always use === for precise check (both value and type)
```
123 + "4" -> 1234 // error in other language
```
* "=" - assignment
* "==" - Compare two values

```
var a = 10;
var b = 10;

if(a==b) {
  console.log("values are equal"); // it work
}
==========================
var a = 10;
var b = "10";

if(a==b) {
  console.log("values are equal"); // it works again
}
==========================
var a = 10;
var b = "10";

if(a===b) { //no type conversion
  console.log("values are equal"); // it won't run
}
```

* we can use value as true value 
```
var a = 10;
if(a) { //true //non zero value
  console.log("working")
}
========================

var a = 0; //false //zero
if(a) {
  console.log("working")
}
=========================

var a = -1;
if(a) { // true //non zero value
  console.log("working")
}
========================

var a = "me";
if(a) { //true //non zero value
  console.log("working")
}
========================
var a = ""; //empty string
if(a) { //false 
  console.log("working")
}
========================

var a = undefined;
if(a) { //false
  console.log("working")
}
=======================

var a = null;
if(a) { //false
  console.log("working")
}
```

### Objects
* JS is not a class-based language(don't need a class to create an object)
* Object consists of properties.
* Object can have methods.
* different ways of creating object in Javascript
  1. Inline - add property dynamically
```
var myObj = {}; //creating empty object
console.log(myObj);
myObj.prop = "Hello"; //adding property to object {prop: "Hello"}
myObj.prop2 = 123; //adding another property to myObj object

console.log(myObj.prop); //getting property from object
```
  
   2. Literal notaion - we know what property we have
```
var myObj = {
  prop: "Hello",
  prop2: 123
}
```
      i. we don't have accessor here - public / private / protected like in java
      ii. we can add properties on the fly
      iii. if you access a property that don't exist - returns undefined

```
var myObj = {
  prop: "Hello",
  prop2: 123
}

console.log(myObj.prop1); //undefined
```

   3. 

#### **(.) dot notation and [] square bracket notation**

```
var myObj = {
  prop: "Hello",
  prop2: 123
}

console.log(myObj[prop2]); 
```

* beneficial when need to work with key with spaces within and key with reserved word (if key is not a valid identofier)
```
var myObj = {
  prop: "Hello",
  prop2: 123,
  "new prop": "ok",
  "1": "one"
}

console.log(myObj[new prop]); //works fine but error when using .notation 
console.log(myObj[1]); //works fine but error when using .notation 
```

* with dynamic key 
```
var myObj = {
  prop: "Hello",
  prop2: 123
}

var myKey = "prop2";
console.log(myObj[myKey]);
```

#### Nested Object
* Object is ref to a memory location, if one object is assign to another variable, both var points to same object
```
var myObj = {};
var newObj = myObj;

//both points to the same object
```
* an object can have properties that point to an another object
```
var myObj = {
  prop: "Hello",
  prop2: 123,
  "objPro": {
     "innerProp": "Inner Prop Value"
  }
}

console.log(myObj.objProp.innerProp);
console.log(myObj.objProp[innerProp]);
```

#### Revisiting operator (===) for Object
```
var myObj = {
  "myProp": "Hello"
}
var myObj2 = myObj // both object points to same variable
console.log(myObj2 === myObj); //true
```

#### Revisiting null and undefined for Object
```
var person = {
  'firstName': 'Ranjan',
  'middleName': null, //initializing a non value
  'lastName': 'Kumar'
}
person.age //undefined //not initializing a non value
```

#### Deleting property from object
```
var person = {
  'firstName': 'Ranjan',
  'middleName': null, //initializing a non value
  'lastName': 'Kumar',
   'age': 25
}

person.age = undefined; // property still exist, not removed

delete person.age; //actual deletion of property
```

### Array
```
var myArr = [10, 20, 30]; // inline
myArr[0] - 10
myArr[1] - 20
myArr[2] - 30
myArr['2'] - 30 // again type coercion
myArr[3] - undefined // similar to access a property of an object which doesn't exist
```

* length of array
```
myArr.length //myArr is an object and we using (.) operator to get length properties
```
* An array is an object with some special properties
* an array is an object whose property name are number
```
myArr = ["hello", "world"]; //length = 2
myArr[2] = "foo"; //length = 3
myArr[200] = "baz" //length = 201

// length count the last index to calculate the size

```
* if i add a value with no index property that is number, the length property unchanged
```
myArr = ["hello", "world"]; //length = 2
myArr["kk"] = "baz" //it will add this property but length remains same, as it counts only property name with integer 
``` 

### Wrapper Object
* is string a primitive?
```
var str = "Hello World";
str.length // 11 ?

// how can we use (dot) notation with primitive

//again
console.log(typeof str); // string, again confusion
```

* Javascript have equivalent Object for primitive
```
var str = "Hello World";
str.length // temp object created, access length, and destryed, this is why str is still string
```

* Type of wrapper object
1. String
2. Number
3. Boolean


### Function
* piece of code that isolated, and called in other pieces of code
```
//declaring a function
function sayHello() {
  console.log("Hello");
}

//calling a function
sayHello();
```

```
//with param
function sayHello(name) { //param list of variable comma separated
  console.log("Hello"+ name);
}

//calling a function
sayHello("ranjan");
```

```
//declaring a function
function sayHello(name, timeOfDay) {
  console.log("Hello " + timeOfDay);
}

//calling a function
sayHello("Ranjan", "afternoon");
sayHello("Ranjan"); //with only one argument?
sayHello("Ranjan", "afternoon", 48); //third argument ingonred
```

* Overloading of function not possible in Javascript
```
function a(){
  console.log("b");
}
function a(){
  console.log("a");
}
a();
```
just run the last function definition, so it print a

* return any value from function using **return** keyword
```
function sum(a, b) {
  return a + b;
}
var returnVal = sum(2, 5);
```

```
function a() {
  return;
}
console.log(a()); // if nothing value returning, it is undefined
```

### Function Expression
* we can also declare a function using function expression
* function is first class value, can be assigned to any variable
* with a function expression, we need to put a semicolon at the end, but with function decaration no need to put a semicolon at end.
```
//function foo is assigned to var a
var a  = function foo() {
  console.log("woring")
};
a(); //value a is a function instance
```

* Anonymous function expression
```
var a  = function () {
  console.log("woring")
};
a(); //value a is a function instance

a = 1; //a loses function if we using anonymous function epression
``` 

* passing function as parameter - function as argument
```
var f = function () {
  console.log("hello");
}

var executor = function (fn) {
  fn();
}

executor(f);
```

```
var f = function (n) {
  console.log("hello "+ n);
}

var executor = function (fn, name) {
  fn(name);
}

executor(f, "ranjan");
```


#### Function on Object - function as an object property
```
var myObj = {
  "testProp": true
}

myObj.myMethod = function() {
  console.log("Function in object");
};

myObj.myMethod();
```

#### this keywords
```
var person = {
  "firstName": "Ranjan",
  "lastName": "kumar",
  "getFullName": function() {
      return **person**.firstName + " " + **person**.lastName; //we need to get the name of object, if we changed the name of object, this will break
   }
}

var fullName = person.getFullName();

//it will gives error when
var person2 = person;
var fullName2 = person2.getFullName();  // undefined undefined
```

```
var person = {
  "firstName": "Ranjan",
  "lastName": "kumar",
  "getFullName": function() {
      return **this**.firstName + " " + **this**.lastName; //we need to get the name of object, if we changed the name of object, this will break
   }
}

var fullName = person.getFullName();
```

```
var person = {
  "firstName": "Ranjan",
  "lastName": "kumar",
  "getFullName": function() {
      return this.firstName + " " + this.lastName;
   },
   "address": {
      "street": "123, 3S Street",
      "city": "35",
      "state": "CA"
   },
   "isFromState": function(state){
      return (this.address.state === state);
   }
}

console.log(person.isFromState("pa"));
```


### Default function arguments
* we get some implicit argument weather we define or not.
```
function add() {
  console.log(arguments);
}
add();
```

* we get some implicit argument weather we define or not.
```
function add(a,b,c) {
  console.log(arguments);
}
add(2,3,4,6,7,8); //with arguments all the params are avaiable
```

### Array Methods
* push - add one element from last
```
var myArr = [4,5,7,2];
myArr.push(300);
```

* pop - remove element from last
```
var myArr = [4,5,7,2, 300];
myArr.push();
```

* shift - remove element from front
```
var myArr = [4,5,7,2, 300];
myArr.shift();
```

* unshift - remove element from front
```
var myArr = [4,5,7,2, 300];
myArr.unshift('55');
```

* forEach - loop through an array
```
var myArr = [4,3,5,7,11,9];

myArr.forEach(function(item, idx, array){
  console.log(item, idx);
})
```

### Other Object

#### Math

#### Date

### Next Step

#### Scopes and Closures

#### Object and Prototypes

#### Asynchronous Javascript - Callbacks and Promises

#### Client Side Frameworks - AngularJS, Jquery, Reacts

#### Server Side Programming - Node, Express




