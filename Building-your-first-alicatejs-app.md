This tutorial will show how building a basic [todo](https://github.com/dryajov/todomvc-app-alicatejs) app in alicatejs. This is the same app used in the [todomvc.com](http://todomvc.com) example.

### Installing alicatejs
To install alicatejs run `npm install --save alicatejs`, this will get and install the latest available version of alicatejs.

### Requirements

##### Runtime
Currently alicatejs requires jquery (or other compatible dom manipulation libraries such as zeptos) and lodash/underscore (the isEqual method is used) loaded at runtime.

##### Build
Alicatejs uses the commonjs module definition, and as such currently relies on [browserify](http://browserify.org/) to generate a runable bundle. _Note, it's possible that in the future other tools similar to browserify will be available, it should be possible to use those tools as long as they are compatible with browserify._

### Alicatejs overview

##### Markup fragments
One of the core principles of alicatejs is the complete absence of logic from the markup. This is accomplished by attaching behaviors to markup elements marked with the `data-aid` attribute. When the framework encounters such an element, it looks it up in its component tree and associates the component with that element, from then on, it is possible to manipulate the state of the markup element from the code.

##### Components
Alicatejs is build around the concept of components as the main building block of the framework. Components are a way of abstracting the complexities of the underlying markup. There are a range of component that map somewhat to dom elements, however, the components are intentionally kept generic so that it is possible to interact with a range of similar markup elements without having to worry about their differences. For example, a `Label` is used to render text, and can do so by attaching to a `<p>`, `<div>`, `<span>` or any other element that is capable of displaying text.

##### Containers and Views
Markup is hierarchical in nature, hence, a way of grouping `Component`s into a tree of objects is required. `Containers` serve that purpose. In general

##### Models
Within the context of the framework, `Model`s encapsulate data that `Component`s consume. In general, a `Component` either consumes data from a `Model` or feeds data to a `Model`. For example, a `Label` would consume data from the `Model`, whereas an `Input` would feed data to a model.

Models are _two-way-bound_, which means that when associated with any `Component`, a change to the model will trigger an update of the `Component`, and vice-versa, an update of the component such as an `Input`, will update the `Model`. As an example, it is possible, and common to share a `Model` with two or more `Components`, such as a `Label` and an `Input`, in which case, every time text is typed into the `Input`, it would automatically get displayed by the `Label`.

To use a model, wrap any kind of object or value with the model, like this:

```javascript
var value = 123;
var model = new Model({data: value});
```

Models are built on top of `Observable`.

##### Routing and Mounting `View`s
In order to render a `View`, it has to be `mount()`ed first. Mounting a `View` associates it with a location.

```javascript
app.mount('index.html', new TodoView()).start();
```

In the example above, the `TodoView` view is `mount()`ed on the `index.html` location. The view gets rendered when that location is loaded by the browser.  

The `start()` loads the default location if one is provided, which triggers the rendering of the view. The `start()` method also takes an alternative location parameter, in which case that location will be loaded instead of the one defined by the `index` property. It is important to either provide an `index` location, or pass one to the start method, otherwise the application will not render anything.


### TodoMVC in alicatejs
As stated above, I'll use the TodoMVC application as an example in this tutorial. The app is a typical todo list, and it should be possible to _add_, _remove_, _hide_, _mark as done_ individual items, as well as _mark as done_ and _clear_ completed items.

<img src="https://raw.githubusercontent.com/wiki/dryajov/alicatejs/todo1.png" alt="todo app" width="300">


##### Directory structure
In general there are no constraints as to how your application is laid out, you can use any directory structure that makes sense for your particular use case.

The TodoMVC app has the following directory structure:

<img src="https://raw.githubusercontent.com/wiki/dryajov/alicatejs/dir-layout.png" alt="directory structure" width="230">

The `js/` dir contains most of the application's files. The `app.js` is the main entry point, it is where the `AlicateApp` gets instantiated and the `TodoView` gets `mount()`ed.

The `todo-view` directory contains the main view and its corresponding components.

 - `todo-view.js` - this view assembles the components that make up the app as well as defines the top text box to add new items. For clarity and maintainability, the todo view has been split into two files, those are `main-component.js` file and `footer-component.js`.
	 -   `main-component.js` - the main section of the app, this is where the list of todo items is declared, as well as its supporting components, such as the completed checkbox, and the remove item button, among others.
	 - `footer-component.js` - the footer section of the app, such as the count of active items, the clear completed button, and the filter buttons to display - _All_, _Active_ or _Completed_ items.
 - `todo-view.html` - the markup fragment for the view.

Below is a more indetail overview of this files.

#### `app.js`
```javascript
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

First, the alicatejs global namespase is imported in to the file with `var Alicatejs = require('alicatejs');`, this will bring in a code ref with all the alicatejs exports available on that code ref. Note, it is also possible to import individual alicatejs files, with the usual `require` syntax. Next, the main application view is imported with `var TodoView = require('./todo-view/todo-view');` its implementation will be discussed in detail in the next section, but its worth nothing that it holds most of the functionality and presentation logic of the application. Lastly, the app's template store is also imported with `var templates = require('./templates.js');`.

##### AlicateApp

The `AlicateApp` serves the purpose of providing core facilities to your applications, such as routing and `View` instantiation, as well as a way of specifying where the application should be rendered on the page.

```javascript
var app = new AlicateApp({
    $selector: '.todoapp',
    templateStore: templates,
    index: 'index.html'
});
```
Below is an overview of the properties that the `app` is being instantiated with.

###### `$selector`
This property accepts a css selector that will be used to lookup the element on the page to attach the app to. Any valid css selector can be used, but keep in mind that if more than one element is matched only the first element will be attached the app.

###### `templateStore`
This is a simple key value store, where html fragments are saved. The store takes the form of:

```javascript
var $templateStore = {};
module.exports = $templateStore;
$templateStore["app/scripts/hello-world/hello-world.html"]='<div data-aid="hello">[THIS WILL BE REPLACED]</div>';
```
It is possible to define the store in the same file where your application is defined like the `app.js` in this case, however, it's usually better to put the templates definitions in its own file. It is also desirable to automate the process of defining and populating the template store using some task automation system such as _grunt_ or _gulp_.

###### `index`
This property indicates the default location to serve when the app is `start()`ed.

#### `todo-view.html`

```html
<header class="header">
	<h1>todos</h1>
	<input class="new-todo" data-aid="new-todo" placeholder="What needs to be done?" autofocus>
</header>
<!-- This section should be hidden by default and shown when there are todos -->
<section class="main" data-aid="todos">
	<input class="toggle-all" type="checkbox" data-aid="toggle-all">
	<label for="toggle-all">Mark all as complete</label>
	<ul class="todo-list">
		<li data-aid="todo-list">
			<div class="view">
				<input class="toggle" type="checkbox" data-aid="todo-completed">
				<label data-aid="todo-item">Buy a unicorn</label>
				<button class="destroy" data-aid="todo-remove"></button>
			</div>
			<input class="edit" value="Rule the web" data-aid="todo-edit">
		</li>
	</ul>
</section>
<!-- This footer should hidden by default and shown when there are todos -->
<footer class="footer" data-aid="footer">
	<!-- This should be `0 items left` by default -->
	<span class="todo-count"><strong><span data-aid="left">0</span></strong> <span data-aid="pluralize">item</span> left</span>
	<!-- Remove this if you don't implement routing -->
	<ul class="filters">
		<li>
			<a data-aid="all" href="#/">All</a>
		</li>
		<li>
			<a data-aid="active" href="#/active">Active</a>
		</li>
		<li>
			<a data-aid="completed" href="#/completed">Completed</a>
		</li>
	</ul>
	<!-- Hidden if no completed items are left ↓ -->
	<button data-aid="clear" class="clear-completed">Clear completed</button>
</footer>

```

#### `todo-view.js`

```javascript
(function () {
	'use strict';

	var Alicatejs = require('alicatejs');
	var View = Alicatejs.View;
	var Container = Alicatejs.Container;
	var Input = Alicatejs.Input;
	var Model = Alicatejs.Model;
	var Repeater = Alicatejs.Repeater;
	var Label = Alicatejs.Label;
	var Button = Alicatejs.Button;
	var Component = Alicatejs.Component;

	var Main = require('./main-component');
	var Footer = require('./footer-component');

	var ENTER_KEY = 13;

	var todoModel = new Model();
	var todosModel = new Model({data: []});

	var count = 0;
	var todoItemsList = [];

	var todos = (Main)(todosModel, todoItemsList);
	var footer = (Footer)(todosModel, todoItemsList);

	var todoInput = new Input({
		id: 'new-todo',
		model: todoModel
	}).on('keyup', function (e) {
			if (e.keyCode !== ENTER_KEY) {
				return;
			}

			if (this.model.get() &&
				this.model.get().length > 0) {
				todoItemsList.push({
					val: this.model.get(),
					id: count++,
					completed: false
				});
			}

			todoModel.set("");
			todosModel.set([]);
			todosModel.set(todoItemsList);

			todos.setVisible(true);
			footer.setVisible(true);
		});

	module.exports = View.extend({
		templateName: 'js/todo-view/todo-view.html',
		children: [
			todoInput,
			todos,
			footer
		]
	});
})();
```
