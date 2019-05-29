# You will can install and make a stateful object after read this page.

First, Download this library from [Here](https://raw.githubusercontent.com/artinZareie/Nine.js/master/dist/nine.min.js), Then add it with `<script src="/path/to/nine.min.js"></script>`

This library will give you an object named NINE in window object. also, for node you can import it by require().

***********************************************
Now, Let's make a new object
***********************************************

copy this line of code to make an nine stateful object: 
`var statefulObject = new NINE.StatefulObject({
            name: 'Artin',
            age: 14
        });`
Actually, `NINE.StatefulObject(initalState: Object)` is its constructor.

> This will return a new object that has these childs: 
* `_state: object`
* `_eventListeners`
* `addListener(name: sting, eventListener: anonymous)`
* `_callListener(name: string)`
* `_callListeners()`
* `setState(state: Object)`
* `getState()`
* `deavtivate(name: string)`
* `activate(name: string)`
* `removeListener(name: string)`

> NOTICE: don't call childs with unserscore suffix.

> And NINE.Subscriber (This is another constructor you can read everything about it [here](https://github.com/artinZareie/Nine.js/wiki/Subscribers)) will return :

* `last_value: any`
* `_subscription: bool`
* `unsubscribe()`
* `subscribe()`