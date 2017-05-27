# Ajax
* Stands for "Asynchronous Javascript and XML", XML - data format (now json is also used as it is much lighter)
* Its use of XMLHttpRequest object to communicate with server
* step to involve - how to make http request
1. Create instance of XMLHttpRequest object 
```
//for compatibility with older browser
if(window.XMLHttpRequest) { //mozilla, safari, chrome, IE7+
  xhr = new XMLHttpRequest;
} else { //IE6 or older
  xhr = new ActiveXObject("Microsoft.XMLHTTP");
}
```

2. 