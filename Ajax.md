# Ajax
* Stands for "Asynchronous Javascript and XML", XML - data format (now json is also used as it is much lighter)
* Its use of XMLHttpRequest object to communicate with server
* step to involve - how to make http request
1. Create instance of XMLHttpRequest object 
```
//for compatibility with older browser
if(window.XMLHttpRequest) { //mozilla, safari, chrome, IE7+
  xhr = new XMLHttpRequest();
} else { //IE6 or older
  xhr = new ActiveXObject("Microsoft.XMLHTTP");
}
```
* Simple example of synchronous request
```
//synchronous request
var xhr = new XMLHttpRequest();
xhr.open('GET', 'abc.txt', false); 
xhr.send(null);
alert(xhr.responseText);
```
1 param - method
2 param - resources
3 param - true - asynchronous / false - synchronous

* using synchronous(false) mode this will work as browser stop further execution and wait for the response
* With asynchronous mode the order of execution not working properly, this is based on different state(readyState)
* xhr.readyState property changes value from 0 - 4 based on state of execution
* Everytime xhr.readyState property getting changes a xhr.onreadystatechange event gets performed

* Simple example of asynchronous request
```
//asynchronous request
var xhr = new XMLHttpRequest();
xhr.onreadystatechange = ajaxHandle;

function ajaxHandle() {
  if(xhr.readyState === 4) {
    var status = xhr.status;
    if((status >= 200 && status < 300) && status == 304) {
      alert(xhr.responseText);
    } else {
      alert("something happens wrong");
    }
  }
}
xhr.open('GET', 'abc.txt', false); 
xhr.send(null);
```

* Simple example of Post request
```

```
