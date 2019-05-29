# Watch on a value in Nine.js by Subscribers and anonymouses
This is one of new objects in Nine.js.

## first, how to make a subscriber ?
> for make a subscriber we need a var!

### Parameters
You Should use NINE.Subscriber() it gets 2 parameters:

* `value(): anonymous`
* `resolver(state, unsubscribe): anonymous`

### Example code

`
var a = 12;
var subscriber = new NINE.Subscriber(
() => {
    return a; 
},
(state, unsubscribe) => {
    console.log("a has been changed!", state);
}
);
a = 11;
a = 10;
a = 20;
`

> the first one should return our variable value and the second one has to process on state; exactly like NINE.StatefulObject()

## Sometimes you want to unsubscribe a value in Subscribers

### Like Where ?
for example, in RxJs in Angular you have to unsubscribe values on NgOnDestry. This is like that but your own!

### We Have two way to unsubscribe that:
1. use unsubscribe() in resolver function.
2. use subscriber.unsubscribe().

### Example for first way :
`
var a = 12;
var subscriber = new NINE.Subscriber(
() => {
    return a; 
},
(state, unsubscribe) => {
    if (state === 20) {
        unsubscribe();
    }
    console.log("a has been changed!", state);
}
);
a = 11;
a = 10;
a = 20;
`

it is better for the time you want to unsubscribe by checking state together.

### Example for second way:
`
var a = 12;
var subscriber = new NINE.Subscriber(
() => {
    return a; 
},
(state, unsubscribe) => {
    console.log("a has been changed!", state);
}
);
a = 11;
a = 10;
a = 20;
document.body.innerHTML = "<!--Some Elements-->";
subscriber.unsubscribe();
`
This way is too useful for spa apps, when you want to stop subscribing in a specified time.

## And You can re-subscribe a var
Example:

`subscriber.subscribe();`

it is not useful but you may use it.
