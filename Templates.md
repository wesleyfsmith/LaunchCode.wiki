Templates are blocks of html code. Each template has a unique name.

```HTML
<template name="hello">
	<h1>
		0
	</h1>
</template>
```

### Handlebars

Handlebars are used in any part of our template we we want to be dynamic. Whenever you see {{somevar}} that part of HTML can change dynamically.

```html
<template name="hello">
	<h1>
		{{count}}
	</h1>
</template>
```

### Yield

Yield is an easy way to include a template inside of another template. 

```html
<template name="hello">
	<h1>
		{{count}}
	</h1>
</template>

<template name="other">

	<h2>
		This is a different template.
	</h2>

	{{> hello}}

</template>
```

Now, when the "other" template is show, the "hello" template will be included inside of it, beneath the **h2** tag.

### Helpers

Helpers flow data from **code -> html**.

So we've got some html, but it's static (our code doesn't change it). In meteor, when we want to update our html with code, we use {{handlebars}}.

```html
<template name="hello">
	<h1>
		{{count}}
	</h1>
</template>
```

Now we need to write the code that will expose count. This is called a helper function. Since templates only exist on the client, helpers must be inside **if (Meteor.isClient)**

```javascript

if (Meteor.isClient) {
	
	Template.hello.helpers({
		count: function() {
			return Session.get('x');
		};
	});

}
```

Now, whenever {{count}} is placed inside the html of our _hello template_ it will show the Session value for 'x'. Whenever 'x' changes, {{count}} will update in html dynamically. Read about reactive sessions if this is confusing.

### Events

Events are the opposite of helpers. The go from **html -> code**. They are triggered when a users interacts with the html, usually a 'click'.

Let's add a button to our html:

```html
<template name="hello">
	<h1>
		{{count}}
	</h1>
	<button>
		click me
	</button>
</template>
```

Now, we want to listen to a specific event. The 'click button' event. Picking a specific event is called an _event selector_.

Now, let's define the function that runs whenever the 'click button' event happens.

```javascript
if (Meteor.isClient) {
	
	Template.hello.events({

		//'click button' is our event selector, it's specifies which event we want to listen to
		'click button': function() {
			//we are going increment the session value of x by 1
			Session.set('x', Session.get('x') + 1);
		}
	});

}
```

So when a user **clicks** on the **button** tag, we will update the **Session value of x**. Since Session is reactive, our **{{count}}** helper from above will re-run and show the new value of x in our html.