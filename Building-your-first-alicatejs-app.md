## Building your first alicatejs app
This tutorial will show how building a basic [todo](https://github.com/dryajov/todomvc-app-alicatejs) app in alicatejs. This is the same app used in the [todomvc.com](http://todomvc.com) example.

### Installing alicatejs
To install alicatejs run `npm install --save alicatejs`, this will get and install the latest available version of alicatejs.

### Structure overview
A common alicatejs app consists of an `AlicateApp` definition and one or more `View`s that implement the different visual parts of the application.

##### Directory structure
In general there are no constraints as to how your application is laid out, you can use any directory structure that makes sense for your particular use case.

##### Runtime requirements
Currently alicatejs requires to have jquery (or other compatible dom manipulation libraries such as zeptos) and lodash/underscore (the isEqual method is used) loaded at runtime.

##### Build time requirements
Alicatejs uses the commonjs module definition, and as such currently relies on [browserify](http://browserify.org/) to generate a runable bundle. It is possible that in the future other tools similar to browserify will be available, it should be possible to use those tools as long as they are compatible with browserify.

### TodoMVC in alicatejs
As stated above, I'll use the TodoMVC application as an example in this tutorial. The app is a typical todo list, and it should be possible to add, remove, hide, mark as done individual items, as well as mark as done and clear completed items.

#### `app.js`
```
(function (window) {
	'use strict';

	var Alicatejs = require('alicatejs');
	var TodoView = require('./todo-view/todo-view');
	var templates = require('./templates.js');

	var AlicateApp = Alicatejs.AlicateApp;

	var app = new AlicateApp({
		$selector: '.todoapp',
		templateStore: templates,
		index: 'index.html'
	});

	app.mount('index.html', new TodoView()).start();

})(window);
```

The `app.js` file define the entry point of the application. A few things are worth noting here.

First, the alicatejs global namespase is imported in to the file with `var Alicatejs = require('alicatejs');`, this will bring in a code ref with all the alicatejs exports available on that code ref. Note, it is also possible to import individual alicatejs files, with the usual `require` syntax. Next, the main application view is imported `var TodoView = require('./todo-view/todo-view');` its implementation will be discussed in detail in the next section, but its worth nothing that it holds most of the functionality of the application. Lastly, the apps template store is also imported with `var templates = require('./templates.js');`.

##### AlicateApp

The `AlicateApp` serves the purpose of providing core facilities to your applications, such as routing and `View` instantiation, as well as a way of specifying where the application should be rendered on the page.

```
	var app = new AlicateApp({
		$selector: '.todoapp',
		templateStore: templates,
		index: 'index.html'
	});
```

###### `$selector`
This property accepts a css selector, that will be used to lookup the element on the page to attach to. Any valid css selector can be used, but keep in mind that if more than one element is matched only the first element will be attached the app.

###### `templateStore`
This is a simple key value store, where html fragments are saved. The store takes the form of:

```
var $templateStore = {};
module.exports = $templateStore;
$templateStore["app/scripts/hello-world/hello-world.html"]='<div data-aid="hello">[THIS WILL BE REPLACED]</div>';
```
It is possible to define the store in the same file where your application is defined like the `app.js` in this case, however, it's usually better to put the templates definitions in its own file. It is also desirable to automate the process of defining and populating the template store using some task automation system such as grunt or gulp.

###### `index`
This property indicates the default location to serve when the app is `start()`ed.

##### Mounting `View`s
In order to render a `View`, it has to be `mount()`ed first. Mounting a `View` associates it with a location.

```
app.mount('index.html', new TodoView()).start();
```

In the example above, the `TodoView` view is `mount()`ed on the `index.html` location. The view gets rendered when that location is loaded by the browser.  The `start()` method causes the router to load the default location defined defined above, which triggers the rendering of the view. The `start()` method also takes an alternative location parameter, in which case that location will be loaded instead of the one defined by the `index` property.
