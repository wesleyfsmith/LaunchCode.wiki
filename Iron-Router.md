# Iron Router

[Iron Router](https://atmospherejs.com/iron/router) is an atmosphere package used to add multiple pages to your app

Iron Router creates routes that map to templates.  This is used to display different pages to the user based on the current URL.

**Example**
		Router.map(function(){
			this.route('home', {path: '/'});
		});  //When the user loads myapp.com/home, serve them the home template

[Read more about Iron Router at the official project page.](https://github.com/iron-meteor/iron-router)