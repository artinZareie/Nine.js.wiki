# Use this library ...

## first, make a new NINE.statefulObject
`
var user = new NINE.statefulObject({
    name: "artin",
    age: 14
});
`

then, let's make two listeners to this user:
`
stateful.addListener('loader', function (state) {
            console.log(state.age * 2);
});
stateful.addListener('table-states', function (state) {
            console.table(state);
});
`
> The first event listener, will log to console age * 2 every time it changes. and the second that called table-states, will show state to the console.

### let's try it
`
user.setState({
    age: 15
});
`

we will see this to cosnole:

`
30
************************************************
+----------+------------+

| name:    | Artin      |

|----------+------------|

| age:     | 15         |

+----------+------------+
`

and let's compare ‍‍‍‍`user.getSate()` with this table:

`user.getSate()`

`
+----------+------------+

| name:    | Artin      |

|----------+------------|

| age:     | 15         |

+----------+------------+
`