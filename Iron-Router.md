# Iron Router

[Iron Router](https://atmospherejs.com/iron/router) is an atmosphere package used to add multiple pages to your app

Iron Router creates routes that map to templates.  This is used to display different pages to the user based on the current URL.
```javascript
	Router.map(function(){
		this.route('home', {path: '/'});
	});  //When the user loads myapp.com/home, serve them the home template
```
When writing root templates, you can include other templates inside your templates.

![YoDawg](https://i.imgflip.com/lorr9.jpg)

This is useful when you want to automatically include navigation bars or headers on every page.  Just write a template for the navigation elements and include that template in other files as needed.


[Read more about Iron Router at the official project page.](https://github.com/iron-meteor/iron-router)