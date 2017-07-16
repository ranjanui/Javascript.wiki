[https://benmccormick.org/2015/09/14/es5-es6-es2016-es-next-whats-going-on-with-javascript-versioning/](https://benmccormick.org/2015/09/14/es5-es6-es2016-es-next-whats-going-on-with-javascript-versioning/)

* Core Language and Browser Extension eg: window, document, global etc
* ECMAScript 3 -> 1999
* ECMAScript 5 -> 2009
* ECMAScript 2015 -> June 2015
* ECMAScript 2017 -> Drafting stage

* ECMAScript -> A language standardized by ECMA International and overseen by the TC39 committee. 
* Javascript -> The commonly used name for implementations of the ECMAScript standard.
* ECMAScript5 or ES2015 ->  5th edition of ECMAScript, standardized in 2009.
* ECMAScript2015 or ES6 -> 6th edition of ECMAScript, standardized in June, 2015.
* ECMAScript2016 -> Expected 7th edition of ECMAScript.

# ES5 Features
[http://speakingjs.com/es5/ch25.html](http://speakingjs.com/es5/ch25.html)
## strict mode: "use strict";
* Provides enhanced error checking and program security.
* can be used as first line of file or inside function for new code, for existing code it may break.

1. variable must be declared in strict mode
```
myVar = "Some value"; //results an error, reference error
```

2. Functions must be declared at the top level of a scope
```
function strictFunc() {
    'use strict';
    if (true) {
        // SyntaxError:
        function nested() {
        }
    }
}

function strictFunc() {
    'use strict';
    if (true) {
        // OK:
        var nested = function () {
        };
    }
}
```
3. this is undefined in nonmethod functions
```
function sloppyFunc() {
    console.log(this === window);  // true
}

function strictFunc() {
    'use strict';
    console.log(this === undefined);  // true
}
```

4. you get a warning when you accidentally forget new with instantiation of constructor.
```
function Point(x, y) {
    'use strict';
    this.x = x;
    this.y = y;
}
var pt = Point(1,2); //TypeError: Cannot set property 'x' of undefined
```

5. Setting and Deleting Immutable Properties Fails with an Exception in Strict Mode
```
var str = 'abc';
function sloppyFunc() {
    str.length = 7;  // no effect, silent failure
    console.log(str.length);  // 3
}
function strictFunc() {
    'use strict';
    str.length = 7; // TypeError: Cannot assign to
                    // read-only property 'length'
}
```

6. Unqualified Identifiers Can’t Be Deleted in Strict Mode
```
delete window.foo;  // browsers
delete global.foo;  // Node.js
delete this.foo;    // everywhere (in global scope)
```

7. Octal numbers are not allowed
```
"use strict"; 
console.log(075); //showing error
```

## New Methods added
* forEach()
* map()
* filter()
* trim()
* isArray()
* every()
* some()
* reduce()


## Object Property Descriptor
* object property now comes with a property descriptor. 
* properties now have three other attributes: **writable**, **enumerable**, and **configurable**.
* All are optional, and true by default
* These properties are of object attributes properties not of object
```
var obj = { age: 26 }
Object.**getOwnPropertyDescriptor(o, "x")** //Object { value: 1, writable: true, enumerable: true, configurable: true }
```
* Object.defineProperty(obj, "Prop", { writable: true, enumerable: true, configurable: true})
```
Object.defineProperty(obj, "age", {writable: false});
obj.age = 30; // in strict mode: Uncaught TypeError: Cannot assign to read only property 'x' of #<Object>
```

* enumerable: false, set properties not to loop through, Object.toString() method can't see non enumerable properties.
```
var obj = {age: 26, gender: "male"};
for(var prop in obj) {
  console.log(prop); //age, gender
}
Object.defineProperty(obj, "age", {enumerable: false})
for(var prop in obj) {
  console.log(prop); //gender
}
```

* **Object.keys()** - Only enumerate enumerable properties and **Object.getOwnPropertyName()** all properties  
```
var obj = {age: 26, gender: "male"};
Object.defineProperty(obj, "age", {enumerable: false})
Object.keys(obj); //["gender"]
Object.getOwnPropertyName(Obj); //["age", "gender"]
```

* configurable property once sets false, we can't change it to true.
* property can be updated, but can not be delete
```
"use strict";
var obj = {age: 26, gender: "male"};
Object.defineProperty(obj, "age", {configurable: false})
obj.age = 100;
delete obj.age; //error
```

* For object protection we have now two more method: Object.seal() and Object.freeze()
* Object.seal() sets every attribute with property configurable false, you can read and write but can't add and delete attribute
* Object.isSealed() to check weather object is sealed or not
```
Object.seal(obj);
Object.getOwnPropertyDescriptor(obj, "age");
//Object{value: 26, writable: true, enumerable: true, configurable: false}
Object.getOwnPropertyDescriptor(obj, "gender");
//Object{value: "male", writable: true, enumerable: true, configurable: false}
```
* Onject.freeze(), similar to Object.seal() with writable property is also false, so you can't add, delete, write attribute
* Object.isFrozen() to check weather an object is frozen or not.
```
"use strict";
Object.freeze(obj);
Object.getOwnPropertyDescriptor(obj, "age");
// Object{value: 26, writable: false, enumerable: true, configurable: false}
Object.getOwnPropertyDescriptor(obj, "gender");
// Object{value: "male", writable: false, enumerable: true, configurable: false}
``` 

### Creating New Object - Object.create(Parent);
```
var Person = {
  canRun: function() {

  },
  canWalk: function() {

  }
};

var bob = Object.create(Person);
Person.isPrototypeOf(bob); // true
```
* Object.create() with some own property
```
var jim = Object.create(Person, {
  name: {
    value: "Ranjan",
    writable: false
  }
})
```




