* Core Language and Environment Extension 
* For browser, methods, and properties using which we can interact with window, document etc called browser extension
* Core language - syntax, program flow, language construct etc
* document is the property of window object. window.document
* in Early days, javascript is purely interpreted language, now there is compilation step to optimize code using javascript engine.
* Javascript event loop: after loading page, javascript running in event loop and waiting for event. for eg as javascript loaded window.onload method called, whatever the callback function assigned to it will be executed.
* Event Queue
* Asynchronous Programming
*  

# Javascript DOM Manipulation 
* [https://plainjs.com/javascript/](https://plainjs.com/javascript/)
## Element vs Node

```
//Some important element /attribute
el.childElementCount
el.tagName
el.children
```
* innerHTML vs innerText - innerText returns text only, remove html tags but innerHTML returns as it is.
```
<div id="content">some text and some <span>inner text also</span>.</div>
```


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
### Create a DOM Element
#### createElement()
```
var el = document.createElement("div");
el.innerHTML = '<p>Hello World!</p>';
document.body.appendChild(el);
```

#### createTextNode()
```
var el = document.createTextNode("Hello World");
document.body.appendChild(el);
```

### Replace a DOM Element - replaceChild()
```
var el = document.querySelector('div');
var newEl = document.createElement('p');
newEl.innerText('<strong>Hello World</strong>');
el.parentNode.replaceChild(newEl, el);
```

### Unwrap a DOM Element
```
// select element to unwrap
var el = document.querySelector('section');

// get the element's parent node
var parent = el.parentNode;

// move all children out of the element
while (el.firstChild) parent.insertBefore(el.firstChild, el);

// remove the empty element
parent.removeChild(el);
```
* jquery - $.unwrap()

### Empty element content
```
var el = document.querySelector('div');
el.innerHTML = '';
```
* $.empty()

### Removing element
```
var el = document.querySelector('div'); // select the first returned <div> element 
el.parentNode.removeChild(el);
```
* $.detach(), $.remove()

### Insert Element after or before another element - using refNode.nextSibling
* Helper function for insertBefore() or inserAfter()
```
function insertAfter(el, referenceNode) {
    referenceNode.parentNode.insertBefore(el, referenceNode.nextSibling);
}

// example
var newEl = document.createElement('div');
newEl.innerHTML = '<p>Hello World!</p>';

var ref = document.querySelector('div.before');

insertAfter(newEl, ref);
```

```
function insertBefore(el, referenceNode) {
    referenceNode.parentNode.insertBefore(el, referenceNode);
}

// example
var newEl = document.createElement('div');
newEl.innerHTML = '<p>Hello World!</p>';

var ref = document.querySelector('div.before');

insertBefore(newEl, ref);
```
** important - Element.insertAdjacentHTML()

### **Text Content** of an Element - textContent or innerHTML(IE8)
```
var el = document.querySelector('a');
console.log(el.textContent);
console.log(el.innerHTML);
```

### get and set **HTML content** - innerHTML
```
var el = document.querySelector('div');

// get HTML content
console.log(el.innerHTML);

// set HTML content
el.innerHTML = '<p>Hello World!</p>'
```

### Append / Prepend
* Using InnerHTML
```
var el = document.querySelector('div');

// append to the element's content
el.innerHTML += '<p>Hello World!</p>';

// prepend to the element's content
el.innerHTML = '<p>Hello World!</p>' + el.innerHTML;
```
* Modifying innerHTML will destroy and rebuild all descendant elements of the container.
* Event handlers bound to any of the destroyed elements are lost in the process and need to be reattached if required
* Using **insertBefore()** and **appendChild()**
```
var el = document.querySelector('div');

// create a p element for inserting in el
var newEl = document.createElement('p');
// use the innerHTML property for inserting HTML content
// or append a textNode to the p element
newEl.appendChild(document.createTextNode('Hello World!'));

// append p as a new child to el
el.appendChild(newEl);

// same result with insertBefore()
el.insertBefore(newEl, null);

// use as second argument the child node you want to insert the new node before
// example: prepend newEl as first child to el
el.insertBefore(newEl, el.childNodes[0]);
```

### Wrap HTML structure arount an element

### Clone an element - cloneNode(boolean)
```
var el = document.querySelector('div');
var foo = el.cloneNode(true); //true for deep copy
```

### Iterating over a list of element 
* Using for loop - we should have length of array in advance 
```
var divs = document.querySelectorAll('div');
for (var i=0; i<divs.length ; i++) {
    divs[i].style.color = "green";
}
```

* Using while loop - 


## Attribute
### set, get and remove properties - ($.prop())
* as element is simply an object so attribute of an element is simply property of an object
```
var el = document.querySelector('a.external');
el.href = 'htpp://www.google.com'
el.title = 'go to external link'
delete el.attr;
```
* for accessing data-attr
```
<a href="#" data-link="http://google.com">Go to google</a>

var el = document.querySelector('a');
a.href = **a.dataset.link**;
```

### Adding, removing and testing class
```
el.classList.add()
el.classList.remove()
el.classList.contains(className)
```

### adding, getting and removing attribute(data-attr also) - ($.data() / $.attr())
```
el.setAttribute('href', 'link')
el.getAttribute('href')
el.removeAttribute('href')

el.setAttribute('data-foo', 'link')
el.getAttribute('data-foo')
el.removeAttribute('data-foo')
```

## Style
### Set and get css style of an element
* getComputedStyle() method //for modern browser, el.currentStyle properties for IE < 9
```
var el = document.querySelector('div');
el.style.backgroundColor = 'green';
el.style.display = 'none';
el.style['border-radius'] = '5px';
``` 

### offset position of element relative parent
```
var el = document.querySelector('div');
console.log(el.offsetLeft, el.offsetTop);
```

### offset position of element relative to document
```
function offset(el) {
    var rect = el.getBoundingClientRect(),
    scrollLeft = window.pageXOffset || document.documentElement.scrollLeft,
    scrollTop = window.pageYOffset || document.documentElement.scrollTop;
    return { top: rect.top + scrollTop, left: rect.left + scrollLeft }
}

// example use
var div = document.querySelector('div');
var divOffset = offset(div);
console.log(divOffset.left, divOffset.top);
```

### height and width of element
```
var box = document.querySelector('div');

// width and height in pixels, including padding and border
// Corresponds to jQuery outerWidth(), outerHeight()
var width = box.offsetWidth;
var height = box.offsetHeight;

// width and height in pixels, including padding, but without border
// Corresponds to jQuery innerWidth(), innerHeight()
var width = box.clientWidth;
var height = box.clientHeight;
```

### Margin of an element
```
var style = window.getComputedStyle ? getComputedStyle(el, null) : el.currentStyle;

var marginLeft = parseInt(style.marginLeft) || 0;
var marginRight = parseInt(style.marginRight) || 0;
var marginTop = parseInt(style.marginTop) || 0;
var marginBottom = parseInt(style.marginBottom) || 0;
```

```
//border
var borderLeft = parseInt(style.borderLeftWidth) || 0;
```

```
var w = window.innerWidth || document.documentElement.clientWidth || document.body.clientWidth;
var h = window.innerHeight || document.documentElement.clientHeight || document.body.clientHeight;
```

## Ajax

## Event
* Binding and Unbinding Events

### Prevent the default action and bubbling up the event
```
function handler(e) {
    // stop the immediate action of this event
    e.preventDefault();

    // prevent the event fro bubbling up
    e.stopPropagation();
}
// attach handler to the keydown event of the document
if (document.attachEvent) 
  document.attachEvent('onkeydown', handler); //IE8
else 
  document.addEventListener('keydown', handler); //IE9+
```

### Keycode from Event
```
function handler(e) {
  var key = window.event ? e.keyCode : e.which;
  console.log(key, e.shiftKey, e.altKey, e.ctrlKey);
}

if(document.attachEvent) {
  document.attachEvent('onkeydown', handler)
} else {
  document.addEventListener('keydown', handler);
}
```

### To get current mouse position
```
function handler(e) {
    e = e || window.event;

    var pageX = e.pageX;
    var pageY = e.pageY;

    // IE 8
    if (pageX === undefined) {
        pageX = e.clientX + document.body.scrollLeft + document.documentElement.scrollLeft;
        pageY = e.clientY + document.body.scrollTop + document.documentElement.scrollTop;
    }

    console.log(pageX, pageY);
}

// attach handler to the click event of the document
if (document.attachEvent) document.attachEvent('onclick', handler);
else document.addEventListener('click', handler);
```
* **Mouse Event Properties**
* clientX, clientY - mouse position relative to browser viewport
* screenX, screenY - mouse position relative to physical screen
* pageX, pageY - mouse position relative to the document
* offsetX, offsetY - relative to the target element
* x, y - similar to clientX, clientY
* layerX, layerY

### Binding and Unbinding Event Handlers
* attachEvent() & detachEvent()
* addEventListener() & removeEventListener()
* $.on() & $.off()
```
//helper function for adding and removing event
function addEvent(el, type, handler) {
  if(document.attachEvent) {
    el.attachEvent('on'+type, handler);
  } else {
    el.addEventListener(type, handler);
  }
}
function removeEvent(el, type, handler) {
  if(document.attachEvent) {
    el.attachEvent('on'+type, handler);
  } else {
    el.addEventListener(type, handler);
  }
}

var el = document.querySelector('textarea');
function foo() {alert("you have clicked")}
addEvent(el, 'click', foo);
removeEvent(el, 'click', foo);
```

* you can also set the event attribute of an element directly. But it's only possible to assign one handler per element:
```
var el = document.querySelector('textarea');

// set callback
el.onblur = function(){ console.log('Blurred textarea'); };

// remove callback
delete el.onblur; //as simple as removing object property

// assign handler to window object
window.onload = function(){ alert('Window has loaded.'); };
```

* live binding: ref [https://plainjs.com/javascript/events/live-binding-event-handlers-14/](https://plainjs.com/javascript/events/live-binding-event-handlers-14/)

* list of events: ref [w3schools](https://www.w3schools.com/jsref/dom_obj_event.asp)

### 

## Effects
### show/hide
```
var el = document.querySelector('div');
el.style.display = "block";
el.style.display = "none";
``


## Utilities