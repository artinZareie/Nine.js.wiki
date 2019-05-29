# You know how to use it in browser, but now learn how to use Nine.js in nodeJs:

## first, download node version:

First, download node version from [nine.node.js](https://github.com/artinZareie/Nine.js/edit/master/dist/nine.node.js)

> Take care that you can't use browser version in node and again you can't use node version in browser!

## Then use require to get contents of file: 

`const NINE = require('/path/to/nine.node.js').NINE;`

> require('/path/to/nine.node.js') will return an object that contains one child (NINE). This NINE is exactly NINE in browser.

### Then write your code and see an example:

`const nine = require('./src/nine.min.js').NINE;
let state = new nine.StatefulObject({
    name: "Artin",
    age: 14
});
state.addListener('logger', (state) => {
    console.table(state);
});
state.setState({
    age: 16
});`