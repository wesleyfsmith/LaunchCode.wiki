Templates are blocks of html code. Each template has a unique name.

```HTML
<template name="hello">
	<h1>
		0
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

So we've got some html, but it's static (our code doesn't change it). In meteor, when we want to update our html with code, we use {{handlebars}}.

```javascript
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

