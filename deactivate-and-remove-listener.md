# If you want to deactivate a listener, you should know this page

*****************************
deactivate a listener
*****************************

as you remeber, we named every listener. now for deactivate them, you should use that name in deactivate function like this:

> first let's make a listener:

`
user.addListener('table', (state) => {
    console.table(state);
});
`
and then make it deactivated:

`
user.deactivate('table');
`

and for reactivate it:

`
user.activate('table')
`

and finally, for remove it:

`
user.removeListener('table');
`