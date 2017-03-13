## Creating Object
* In ES6 we have class keyword, but in ES5 we don't have class
* Object - Real world entity
  1. inline object 
```
var myObj = {}; //empty object
console.log(myObj);

//adding property
myObj.foo = "Hello";
myObj.bar = "world";
```

  2. Object Initializer
```
var myObj = {
  "foo": "Hello",
  "bar": "world",
  "address": {
    "street": 123,
    "city": "patna",
    "country": "LA"
  }
}
//properties can be access using .(dot) operator or using [] (square brackett operator)
//using this way is not good for creating multiple object
```

```
//another way to create object
function createEmployeeObject(firstName, lastName, gender, designation) {
  var newObj = {}; //initilize empty object
  newObj.firstName = firstName;
  newObj.lastName = lastName;
  newObj.gender = gender;
  newObj.designation = designation;
  return newObj;
}

var emp = createEmployeeObject("Ranjan", "Kumar", "Male", "Software Engineer")
```

```
//using constructor function, require new keyword to create new keyword
//don't need to create empty object and return that object
function createEmployeeObject(firstName, lastName, gender, designation) {
  //var newObj = {};
  this.firstName = firstName;
  this.lastName = lastName;
  this.gender = gender;
  this.designation = designation;
  //return newObj;
}

var emp = **new** createEmployeeObject("Ranjan", "Kumar", "Male", "Software Engineer");

// new save two lines of code, creating empty object and return object
```

```
// type 1
var bicycle = {
  "cadence": 50,
  "speed": 20,
  "gear": 4
}

// type 2
function createBicycle(cadence, speed, gear) {
  var bycycleObj = {};
  bycycleObj.cadence = cadence;
  bycycleObj.speed = speed;
  bycycleObj.gear = gear;
  return bycycleObj;
}
var byc1 = createBicycle(50, 30, 10);

//type 3
function createBicycleConstructor(cadence, speed, gear) {
  var this = {};  //line1
  this.cadence = cadence;
  this.speed = speed;
  this.gear = gear;
  return this; //line last
}
var byc1 = createBicycle(50, 30, 10);

//to remove line1 and line last, you need to use new keyword
function createBicycleConstructor(cadence, speed, gear) {
  this.cadence = cadence;
  this.speed = speed;
  this.gear = gear;
}
var byc1 = new createBicycle(50, 30, 10);
```

```
//regular function
function createBicycleConstructor(cadence, speed, gear) {
  var abc = {};  //line1
  abc.cadence = cadence;
  abc.speed = speed;
  abc.gear = gear;
  return abc; //line last
}
var byc1 = new createBicycle(50, 30, 10);
//this still works, line1 and linelast is there, still using new keyword
```
```
//what constructor fucntion without new keyword
function createBicycleConstructor(cadence, speed, gear) {
  this.cadence = cadence; //created this var on global object
  this.speed = speed;//created this var on global object
  this.gear = gear;//created this var on global object
}
var byc1 = createBicycleConstructor(50, 30, 10); //it is undefined, because constructor function is not returning anything

```


## Function Execution and the **this** reference - Execution context
* Type of execution - 
  1. Regular mode of calling of function
  2. Constructor way of calling a function
  3. 
  4. 

```
// 1. Regular mode of function execution 
function foo() {
  console.log("Hello");
}
foo();

// 1a. Regular mode of function execution, with function expression
var foo = function() {
  console.log("Hello");
}
foo();// function object

//2. property of an object
var obj = {};
obj.foo = function() {
  console.log("Hello world");
}

obj.foo();

//3. Using it as constructor
new foo();


//4. using call method of the function object
foo.call();

function Bicycle(cadence, speed, gear, tyrePressure) {
  this.cadence = cadence;
  this.speed = speed;
  this.gear = gear;
  this.tyrePressure = tyrePressure;
  this.inflateTires = function() {
    this.tyrePressure += 3;
  }
}
var byc1 = Bicycle(50, 30, 10, 40);
byc1.infalteTires(); //calling function on the self object instance

function Mechanic(name) {
  this.name = name;
}
var mike = new Mechanic('Mike');

mike.inflateTires = byc1.inflateTires();
mike.inflateTires(); //it will undefined, because mike this reference doesn't have inflateTires() function
```

* in javascript function is an object, and it has a properties called call()
```
function foo() { this.abc = def}

foo()
is similar to 
foo.call({}) -> the object passed is bind to function this
```

```

function Bicycle(cadence, speed, gear, tyrePressure) {
  this.cadence = cadence;
  this.speed = speed;
  this.gear = gear;
  this.tyrePressure = tyrePressure;
  this.inflateTires = function() {
    this.tyrePressure += 3;
  }
}
var byc1 = Bicycle(50, 30, 10, 40);
byc1.infalteTires(); //calling function on the self object instance

function Mechanic(name) {
  this.name = name;
}
var mike = new Mechanic('Mike');

mike.inflateTires = byc1.inflateTires();
mike.inflateTires.call(byc1); //this is the 4th way of calling the method called this.call method
```


## Prototypes
* blueprint for creating an object, similar to classes in other languages
* every time when creating a function object, it will automatically be created two objects, one is the actual object and another one javascript engine created is the prototype.
* Javascript engine created properties on the object what you have created called prototype using which you can access the prototype object created by javascript engine - Prototype object
* if i use new keyword with function, another object created which having _proto_ property which pointing the same object Prototype.
```
function foo() {}
foo.prototype

var newObj = newfoo()
newObj // it has _proto_ properties

if we add any properties to prototype object, it will be accessible via _proto_ properties because both pointing to the same prototype object
```

* 
