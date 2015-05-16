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

## Collections
# Users