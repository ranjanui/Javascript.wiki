# ES6
* Standard for scripting language
* Not all features supported by all browser

## Intro
* Superset of ES5 / JAVASCRIPT
* Transpiler - Traceur, **Babel**, (Google Chrome Canary)
* **Setup babel**


* Setup Traceur
- npm install traceur -g
- traceur file1.js //output of file1.js
- traceur --out output.js a.js b.js //compile a.js, b.js to outpul.js 
- traceur --dir inputDir outputDir 
- include output.js to html directly not works
-- for this we need to add traceur.js file which is actually compiler and bootstrap.js

- set harmony flag for chrome: chrome://flags - enable harmony flag


## const
```
 const pi = 3.14;
 pi = 3; //error
```
```
 const x = 19;
 const x = 17; //error
```
```
 const obj = {name: "ranjan", age: 27}
 obj.name = "gautam";
```

## let
* lexical scope (local scope)
* block level access.
```
let x = 10;
```

## Arrow Function
* Short and concise syntax for writing function
* removed function keyword
* use of Fat arrow
```
function cricleArea1(r) {
  var PI = 3.14;
  return PI * r * r;
}

let cricleArea1 = (r) => {
  var PI = 3.14;
  return PI * r * r;
}
```

* if function has only one statement and one param, we can omit parenthesis
* we can omit return keyword for returning only value
```
  const getArrowValue = m => 10*m
```

* you have multiple params you parenthesis
```
  const getArrowVal = (m, bonus) => 10*m+bonus;
```

* if you have multiple statements in function
```
  const getArrowVal = (m, bonus) => {
     let x = 10*m + bonus;
     return x;
  }
```


## Lexical this
* Local this to the function
```
var employee = {
  id: 1,
  greet: function() {
    console.log(this.id);
  }
}
employee.greet() //working fine
```

```
var employee = {
  id: 1,
  greet: function() {
    setTimeout(function() {
      console.log(this.id)
    }, 1000)
  }
}
employee.greet() //not working 
```

```
var employee = {
  id: 1,
  greet: function() {
    var that = this;
    setTimeout(function() {
      console.log(that.id)
    }, 1000)
  }
}
employee.greet() //working fine
```

```
var employee = {
  id: 1,
  greet: function() {
    setTimeout(() => {
      console.log(this.id)
    }, 1000)
  }
}
employee.greet() //working fine
```

## Default Function Parameter

* if the parameter is not specified during function call, then its value would be undefined
```
let getValue = function(val) {
  console.log(val);
}
getValue(); //no value passsed as param
```

```
let getValue = function(val = 10, bonus=5) { //default value
  console.log(val+bonus);
}
getValue(); //15
getValue(20); //25
getValue(20, 30); //50
getValue(undefined, 30); //40 ignored first parameter
```

```
let getValue = function(val = 10, bonus=val*0.1) { //default value
  console.log(val+bonus);
}
getValue(); // 11 //arguments.length = 0
getValue(20); //22 //arguments.length = 1
getValue(20, 30); //50 //arguments.length = 2
```

## Rest Operator

```
let displayColors = function() {
  for(let i in arguments) {
    console.log(arguments[i]);
  }
}
displayColors('Red');
displayColors('Red', 'Blue');
displayColors('Red', 'Blue', 'Green');
```


* Suppose we want to display some message before printing the colors
```
let displayColors = function(message) {
  console.log(message);
  for(let i in arguments) {
    console.log(arguments[i]);
  }
}

let message = "List of colors";
displayColors(message, 'Red'); //working ridiculously
displayColors(message, 'Red', 'Blue');
displayColors(message, 'Red', 'Blue', 'Green'); 
```

```
let displayColors = function(message, ...colors) {
  console.log(message);
  for(let i in colors) {
    console.log(colors[i]);
  }
}

let message = "List of colors";
displayColors(message, 'Red'); //working correctly
displayColors(message, 'Red', 'Blue');
displayColors(message, 'Red', 'Blue', 'Green'); 
```

## Spread Operator (opposite to Rest Operator)
*  used during function call, while rest operator used during function definition.
```
let displayColors = function(message, ...colors) {
  console.log(message);
  for(let i in colors) {
    console.log(colors[i]);
  }
}

let message = "List of colors";
let colorArr = ['Orange', 'Yellow', 'Indigo'];

displayColors(message, ...colorArray);
```


## Object Literal (Shorhand notation)

* if keys for an object is same as value, we omit variable that is used for value of an object
```
let firstName = 'Chandler';
let lastName = 'Bing';

let person = {
  firstName: firstName,
  lastName: lastName
}
console.log(person);
```

```
let firstName = 'Chandler';
let lastName = 'Bing';

let person = {
  firstName,
  lastName
}
console.log(person);
```

```
let firstName = 'Chandler';
let lastName = 'Bing';

let person = {
  firstName,
  lastName
}

function createPerson(firstName, lastName, age) {
  let fullName = firstName + " " + lastName;

  return {
    firstName,
    lastName,
    fullName,
    isSenior() {  //shorhand notation for function
      return age > 60;
    }
  }
}

let p = createPerson("Ross", "Geller", 32);

console.log(p.firstName);
console.log(p.lastName);
console.log(p.fullName);
console.log(p.isSenior());
```

* we can use variable as property name
```
let ln = "last name";
var person = {
  "first name": "Chandler",
  [ln] : "Kumar"  //need to use square bracket
}  

console.log(person);
```

## Destructuing Array

```
let employee = ["raj", "shyam", "male"];
let [fname, lname, gender] = employee;

console.log(fname);
console.log(lname);
console.log(gender);
``` 

```
let employee = ["raj", "shyam"];
let [fname, lname, gender] = employee;

console.log(fname);
console.log(lname);
console.log(gender); //undefined
```

```
let employee = ["raj", "shyam", male];
let [, , gender] = employee;

console.log(gender); //male
```

* using rest operator
```
let employee = ["raj", "shyam"];
let [fname, ...element] = employee;

console.log(fname);
console.log(element); 
```

* can also assign default value
```
let employee = ["raj", "shyam"];
let [fname, lname, gender="female"] = employee;

console.log(gender); //female
```


## Destructruing Object
```
let employee = {
  fname: "raj", 
  lname: "shyam"
  gender: "Male"
};
let {fname, lname, gender} = employee;

console.log(fname);
console.log(lname);
console.log(gender); 
```

* we can use alias
```
let employee = {
  fname: "raj", 
  lname: "shyam"
  gender: "Male"
};
let {fname: f, lname: l, gender: g} = employee;

console.log(f);
console.log(l);
console.log(g); 
```


## String Template(Template Literal)
* Earlier in javascript
```
var name = "Jhon";
var str = "Hello " + name + ", Welcome to the JS world";
```

* In ES6 - we use backtick 
```
var name = "Jhon";
var str = `Hello ${name}, Welcome to the JS world`;
```

* you can also include single as well as double quotes
```
let str = `Hello "Ranjan", welcome to 'world' of wonder`
``` 

* It support multiline string, using backtick white spaces are significant
```
let str = `Hey there,
welcome to the world of wonder
`
```

## for of loop -used with Iterable and array
* Using for in loop
```
let colors = ['red', 'green', 'blue'];
for (let index in colors) {
   console.log(colors[index]); //red green blue
}
```

* Using for of loop
```
let colors = ['red', 'green', 'blue'];
for (let color of colors) {
   console.log(color); // red green blue
}
```

* Using for in loop with string
```
let str = "ABC";
for (let index in str) {
   console.log(str[index]); //A B C
}
```

* Using for of loop with string
```
let str = "ABC";
for (let s of str) {
   console.log(s); //A B C
}
```


# Class

* special function with a keyword class, instantiated with new keyword
* typeof is function
```
class Employee {

}
let emp = new Employee();
console.log(typeof emp); //function
```

* Classes is not hoisted as functions are.
```
employee(); //due to hoisting it wont show error
function employee() {}
employee();
```

```
let emp = new Employee(); //working fine 
class Employee {}
let emp = new Employee(); //working fine
```

* Adding method to the class is same adding method to the prototype object.
```
class Employee {
   greet() {}
}
let p = new Employee();
console.log(p.greet === Employee.prototype.greet); //true
```

* class body can contains only methods not properties (3 types of methods)
1. Constructor Methods: one per class, initialising object
2. Static Method: That can run without referring to instance of class, directly with the name of class
3. Prototype Method: Normal method for class

```
class Person {
   constructor(name) {
      this.name = name;
      console.log(this.name+ " constructor");

   }
   static staticMethod() {
      console.log("static method");
   }
   greet() {
      console.log("Hello "+ this.name );
   }
}
let p = new Person("Ranjan"); //constructor
Person.staticMethod(); //static function call
p.greet(); //prototype method call
```

* **Inheritance** extends keyword, if there is no constructor available for instance of class, it will call of constructor of parent class 
```
class Person{
   constructor(name) {
      this.name = name;
      console.log(this.name)
   }
}
class Employee extends Person{}

let emp = Employee('Ranjan'); //Ranjan calls constructor of parent class
```

```
class Person{
   constructor(name) {
      this.name = name;
      console.log(this.name + " Parent constructor");
   }
   getID() {
      return 10;
   }
}
class Employee extends Person{
   constructor(name) {
      super(name); //parent class constructor call first
      this.name = name;
      console.log(this.name + " Child constructor");
   }
   getID() {
      return 50;
   }
}

let emp = Employee('Ranjan'); //Ranjan Parent constructor Ranjan Child constructor
console.log(emp.getID())
```

* if derived class has the method available the it calls, other wise looks for parent
* if you want to call parent class method call super.getID()

# Modules
* Keeping related code together
* export / import - variable and function
* module loader - traceur/ babel/ 
* npm install es6-module-loader traceur systemjs
* Create a HTML file
```
<html>
  <head>
    <script src="../traceur.js"></script>
    <script src="../system.src.js"></script>
    <script src="../es6-module-loader-dev.js"></script>
  </head>
  <body>
    <script>
       System.import('src/moduleA.js');
    </script>
  </body>
</html>

ModuleA.js

ModuleB.js

```

* two type of exports - named and default
```
ModuleA
export let fname = "Ranjan";
export let lname = "kumar";

ModuleB
import {fname, lname} from './ModuleB.js'
console.log(`${fname} ${lname}`);
```

```
ModuleA
let fname = "Ranjan";
let lname = "kumar";
export {fname, lname};

ModuleB
import {fname, lname} from './ModuleB.js'
console.log(`${fname} ${lname}`);
```

```
ModuleA
let fname = "Ranjan";
let lname = "kumar";
export {fname, lname};

ModuleB
import {fname as f, lname as l} from './ModuleB.js'
console.log(`${f} ${l}`);
```

* **default** export: if we have one variable or function to be exported, use export default
* don't need to use curly braces in import statement, also don't necessary to be match the exported variable
```
ModuleA
let name = `Ranjan`;
export default name

ModuleB
import **firstName** from './ModuleA.js';
console.log(firstName)
```
* for alias with default we need to use curly braces
```
ModuleB
import {firstName as **n**} from './ModuleA.js';
console.log(n)
```
* it also exporting class and function
```
ModuleA
export function greet(msg) {
   console.log(msg);
}
export class GreetMessage {
   constructor() {
      console.log('running constructor');
   }
   greet() {
      console.log('Hello world')
   }
}

ModuleB
import {greet, GreetMessage} from './ModuleA.js';
greet();
let gm = new GreetMessage();
gm.greet();
```

* Whenever a module is loaded it is hoisted at th top
* imports are read only, you can not change value


# Sets & Maps
* In ES5 there one type of collection - Array
* Set - a list of value, but can not contains duplicate value
* **Set** is used for check weather value exist or not
* **Map** is used for retrieve the value

* Implementation using es5
```
//set
let mySet = Object.create(null);
mySet.id = true; //true / 1 / 0
if(mySet.id) { //check value
   console.log("Value Exist"); //true -> true, 1 -> true, 0-> false
}
//not sure weather it checks for non zero value or value exists


//map //collection of key value pair
let myMap = Object.create(null);
myMap.name = "Ranjan";
let val = myMap.name;
console.log(val); //print Ranjan


myMap[100] = "Hello"; //using key as number
console.log(myMap["100"]); //but object property can only be string, this can be huge problem

let ob1 = {};
let ob2 = {};

myMap[ob1] = "World";
console.log(myMap[ob1]); //print world
console.log(myMap[ob2]); //print world
//because key only be string and string representation of these object are same [object object] 
//ob1.toString() is equal to ob2.toString() 
```
* With the help of above example we just missing some data structre that works well for mapping value, that is why sets and maps are useful

* Sets - data structure that keeps unique value 
```
let mySet = new Set();
mySet.add('Hello'); // adding element
console.log(mySet.size); //getting size

mySet.add(1); //mySet.size - 2
mySet.add(1); //mySet.size - 2 //duplicate value

let ob1 = {};
let ob2 = {};

mySet.add(ob1);
mySet.add(ob2);

mySet.size; //it is 4, object not converted to string type
```

```
let mySet = new Set([1,2,3,4,4,4]);
mySet.size; //4, cause it ignore the repeated value
```

* we can also chained the set methods
```
let mySet = new Set().add('Hello').add('world');
mySet.size; //2
```
* we can check for value is there or not in set, and also we can delete items
```
mySet.has('world'); //returns true/false
mySet.delete('world'); //if it there in set true else false
```

# weakset
* earlier was also called strong set.
* let's see an example: 
```
let mySet = new Set();
let key = {};
mySet.add(key);
console.log(mySet.size); //1

key = null; //now it is not an object
console.log(mySet.size); //1

//for retrieving
key = [...mySet][0]; //key object loose the ref, but in set it is still alive
```
* to overcome this situation, that when reference of object disappear, ref of that object in set also going to be disappear, we use weakset
* weakset similar to set - it has add, delete, size everything what set is having
* but it is only used with object not with primitives

```
let mySet = new WeakSet();
let key = {};
mySet.add(key);
console.log(mySet.has(key)); true
key = null;

//now we can not use mySet.has(key); because we need at least one ref to run this
```

* Memory is handled properly

# Map










# Syllabus _ref_: [Understanding ECMAScript 6](https://leanpub.com/understandinges6/read)

* Introduction 
* [Block Binding](https://leanpub.com/understandinges6/read#leanpub-auto-block-bindings)
* const & let - block scoping
* Arrow Function
* 

## Introduction
The JavaScript core language features are defined in a standard called ECMA-262.


## Block Binding
Variable declarations using var are treated as if they are at the top of the function (or global scope, if declared outside of a function) regardless of where the actual declaration occurs; this is called hoisting.

Block-level declarations are those that declare variables that are inaccessible outside of a given block scope. Block scopes, also called lexical scopes, are created:
1. Inside of a function
2. Inside of a block (indicated by the { and } characters)

**let** similar to var but with block level scope
If an identifier has already been defined in a scope, then using the identifier in a let declaration inside that scope causes an error to be thrown.
let will not redefine an identifier that already exists in the same scope
=====================================
var count = 10;
let count = 10; //error thrown
=====================================

on the other hand if we can use same identifier in different scope for let
var count = 30;
// Does not throw an error
if (condition) {
    let count = 40;
    // more code
}
====================================

**const** declaration
once declared a value using const, we can't change it ever and we have to initialized at the time of declaration.
eg: const max_size; //throw error
    const max_size = 20; //valid
reassigning value to const will throw an error

Accessing variable defined by either let or const before declaration will cause an Reference Error.
 





### Array Function
An arrow function expression has a shorter syntax that function expression and doesn't bind it's own this, arguments, super and new.target