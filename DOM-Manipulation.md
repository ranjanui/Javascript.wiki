# Javascript DOM Manipulation 
* [https://plainjs.com/javascript/](https://plainjs.com/javascript/)
## Element vs Node

## Selecting
### document.querySelectorAll('element/class/attribute') - returns array of element
```
var elems = document.querySelectorAll('div.foo');
for(var i=0; i< elems.length; i++)
  console.log(elems[i].innerHTML);

var elems = document.querySelectorAll('div.foo, a.xyz'); //return all div with foo and link with class xyz

var matches = document.querySelectorAll("input[type='text']");
```
* also called on rootElement rootElement.querySelector('a.xyz')
```
var container = document.getElementsByTagName('section');
var item = container[0].getElementsByClassName('a.inner');
```

### document.querySelector('element/class/attribute') - returns first matching element
```
var elem = document.querySelector('div.foo');
or
var elem = document.querySelectorAll('div.foo')[0]; //both are same

```

* Helper function we can use using querySelector
```
function $(selector, context) {
  return (context || document).querySelectorAll(element);
}

function $1(selector, context) {
  return (context || document).querySelectorAll(element);
}

var match = $('div.foo'); //select all div.foo
var match2 = $('div.foo', 'div.bar'); //select all div.foo inside div.bar container
var match3 = $1('div.baz'); //select first div.baz match
```

### getElementsByClassName() - returns array of element
* selecting DOM elements by class name in modern browsers. Does not work in IE 8 and below.
```
var list = document.getElementsByClassName('foo');

// get the number of selected elements
console.log(list.length);

// iterate over elements and output their HTML content
for (var i=0; i<list.length; i++)
    console.log(list[i].innerHTML);
```

### getElementsByTagName 
* selection based on element name
* returns list of element 
```
var el = document.getElementById('foo');
el.innerHTML = 'Hello World!';
```

### getElementById() - returns an element
```
var el = document.getElementById('foo');
el.innerHTML = 'Hello World!';
```

## Dom Traversing
### match element selector - el.matches('.foo')
```
var el = document.querySelector('span');
console.log(el.matches('.foo'));
```

### get parent element node - el.parentNode
```
var el = document.querySelector('div');
var parent = el.parentNode;
console.log(el.parentNode.firstChild) - first child of parent :)
```

### get siblings of an element - nextSibling, previousSibling
```
var previous = el.previousSibling;
var next = el.nextSibling;
```

### closest element by selector - el.closest('div') - closest ancestor
```
el.closest('div')
```

### Child of an element - el.childNodes
```
el.childNodes
el.firstChild
el.lastChild
```

## Manipulation

## Attribute

## Style

## Ajax

## Event

## Effects

## Utilities