# How closures work
Example:
```javascript
function person() {
  let name = 'Paula';
  
  return function displayName() {
    console.log(name);
  };
}

const Paula = person();
peter(); // prints 'Paula'
```
In the code above the `daisplayName()` function is a closure: [read this for more](https://blog.bitsrc.io/a-beginners-guide-to-closures-in-javascript-97d372284dda)