# Iron Router

[Iron Router](https://atmospherejs.com/iron/router) is an atmosphere package used to add multiple pages to your app

Iron Router creates routes that map to templates.  This is used to display different pages to the user based on the current URL.

	Router.map(function(){
		this.route('home', {path: '/'});
	});  //When the user loads myapp.com/home, serve them the home template

When writing root templates, you can include other templates inside your templates.
![YoDawg](https://imgflip.com/i/lorr9)


[Read more about Iron Router at the official project page.](https://github.com/iron-meteor/iron-router)