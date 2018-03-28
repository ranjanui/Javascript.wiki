## Looping over array
#### Using while
```
let index = 0;
const arr = [1,2,3,5,7,3,9,6];
while(index < arr.length) {
  console.log(arr[index]);
  index++;
}
```

#### Using for loop
```
let arr = [1,2,3,5,7,3,9,6];
for(let i=0; i<arr.length; i++) {
  console.log(arr[index]);
}
```

#### Using forEach
let arr = [1,2,3,5,7,3,9,6];
arr.forEach(function(item, index, array) {
  console.log(item);
})

#### Using map