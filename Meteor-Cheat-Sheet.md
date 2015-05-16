# Templates
## Helpers
## Events
# Reactive Data
## Session

While the syntax looks different, a session is just dictionary (a collection of 'keys' mapped to values). Keys can be any string. Values can be a _Number, Boolean, or String_.

Only available inside of **if(Meteor.isClient)**

For example, let's say we wanted to represent the following data.

| Key        | Value           |
| ------------- |:-------------:|
| x      | 0 |
| y      | true      |
| cat | 'this is a string' |

We would use the following code:
```javascript
if (Meteor.isClient) {
	
	//inital values
	Session.setDefault('x', 0);
	Session.setDefault('y', true);
	Session.setDefault('cat', 'this is a string');

	//reading values
	Session.get('x'); //returns 0
	Session.get('y'); //return true
	Session.get('cat'); //return 'this is a string'

	//updating values
	Session.set('x', 1); 
	Session.set('y', false);  true
	Session.set('cat', 'new string');
}
```

Now, what if we wanted to update the 'x' value by add + 1 to it. We would need to retrieve the current value, increment it, and then set the new value.
```javascript
Session.set('x', Session.get('x') + 1);
if (Meteor.isClient) {
	//retrieve current value, increment, and share in variable
	var newX = Session.get('x') + 1;

	//now update 'x'
	Session.set('x', newX);

	//we could also do the two steps above in one step if we inline our code
	Session.set('x', Session.get('x') + 1);
}
```

Session value are reactive, so if you return a session inside of a template helper, it will re-run each time that session value changes.

If this is our javascript:

```javascript
if (Meteor.isClient) {
	
	Template.hello.helpers({
		count: function() {
			return Session.get('x');
		}
	});

}
```

And here's our html:

```HTML
<template name="hello">
	<h1>
		{{count}}
	</h1>
</template>
```

**{{count}}** inside of the **<h1>** tag will update each time the 'x' on Session changes.

## Collections
# Users