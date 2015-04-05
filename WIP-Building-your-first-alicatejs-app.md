This tutorial will show how to build a basic [todo](https://github.com/dryajov/todomvc-app-alicatejs) app in alicatejs. This is the same app used in the [todomvc.com](http://todomvc.com) example.

### Installing alicatejs
To install alicatejs run `npm install --save alicatejs`, this will get and install the latest available version of alicatejs.

### Requirements

##### Runtime
Currently alicatejs requires jquery (or other compatible dom manipulation libraries such as zeptos) and lodash/underscore (the isEqual method is used) loaded at runtime.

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
	 - `footer-component.js` - the footer section of the app, such as the count of active items, the clear completed button, and the filter buttons to display _All_, _Active_ or _Completed_ items.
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

#### **`todo-view.html`**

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
This is the main markup fragment of the app. This file has three sections; _header_, _main_ and _footer_. The _header_ section defines the title and the main input box to add new todo items. The _main_ section displays the todo items as a list. The _footer_ displays the count of active todos, and allows you to filter the by state, display _all_, _completed_ and _active_ items, as well as clean the completed items. Each of the sections is mapped to a file, the _header_ section is in `todo-view.js`, _main_ is in `main-component.js` and _footer_ in`footer-component.js`. 

#### **`todo-view.js`**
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
	var utils = require('./utils');
	var constants = require('./constants');

	var displayFilter = {filter: constants.SHOW_ALL};

	var todoModel = new Model();
	var todosModel = new Model({data: []});

	var count = 0;
	var todoItemsList = [];

	var todos = (Main)(todosModel, todoItemsList, displayFilter);
	var footer = (Footer)(todosModel, todoItemsList, displayFilter);

	var todoInput = new Input({
		id: 'new-todo',
		model: todoModel
	}).on('keyup', function (e) {
			if (e.keyCode !== constants.ENTER_KEY) {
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
			todosModel.set(utils.getItemsToDisplay(todoItemsList, displayFilter.filter));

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

This is the main file that defines the `View` and pulls in the markup fragment. It defines an `Input` component  with the `new-todo` id, this id is bound to the `<input>` element in the _header_  section in the markup fragment above. When text is entered into the input field, the `todoModel` model is updated with the contents of the input. 

When the user finishes entering a new item, we add it to the list on the enter key press, with the `keyup` event handler. Inside the event handler body we first check that the _enter_ key was pressed, if it was, then we add the contents of the input box to `todoItemsList`, then we set that as the contents of the `todosModel`, which triggers the redraw of the _main_ section.

In order to understand some of the steps taken to update the models above, I want to talk about a few gotchas with javascript references and alicatejs models. When a model is about to be updated, the new contents are compared against the old using underscore's `isEqual` method. If the new and old values are the same, the model is not updated, consequently, none of its observers are notified, and essentially nothing happens. When you wrap a reference, such as an array reference, with a model, when the object pointed to by that reference is updated directly, as it is the case with the `todoItemsList`, then calling `set` on the model with `todoItemsList` will not trigger an update, since the two values are the same. In order to force the model to update, we reset its contents to an empty list, and immediately after that we set the `todoItemsList` on the model again, this triggers the update on all of the model's listeners, which forces the todo list to update with the new values. As an alternative, calling `update` directly on the model, will trigger the update on the model explicitly, keep in mind that you would have to pass the `new` and `old` values explicitly as well.

##### `todosModel`
Alicatejs relies on observable models to propagate change across components. In the case of the todo app, the `todosModel` is manipulated by a few other components, mainly to trigger the todo items list to update with a new set of values. 

##### `todoItemsList`
This is the storage for the todo items. A todo item has the following structure:

```javascript
{
	val: this.model.get(),
	id: count++,
	completed: false
}
```

#### **`main-component.js`**

```javascript
module.exports = function (todosModel, todoItemsList, displayFilter) {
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

	var utils = require('./utils');
	var constants = require('./constants');

	var comletedAll = false;
	var toggleAll = new Button({
		id: 'toggle-all',
		isVisible: function () {
			return this.visible = todoItemsList.length > 0;
		}
	}).on('click', function () {
			comletedAll = !comletedAll;
			todosModel.set([]);
			for (var i in todoItemsList) {
				if (todoItemsList[i].completed !== comletedAll) {
					todoItemsList[i].completed = comletedAll;
				}
			}

			todosModel.set(utils.getItemsToDisplay(todoItemsList, displayFilter.filter));
		});

	var todosList = new Repeater({
		id: 'todo-list',
		model: todosModel,
		onItemRender: function (item) {
			var that = this;
			var completed = item.getModelData().completed;
			var itemModel = new Model({data: item.getModelData().val});

			var editItem = new Input({
				id: 'todo-edit',
				model: itemModel
			}).on('keyup', function (e) {
					if (e.keyCode !== constants.ENTER_KEY) {
						return;
					}
					editTodoItem(this);
				})
				.on('blur', function () {
					editTodoItem(this);
				});

			function editTodoItem(elm) {
				itemText.text = elm.getModelData();
				item.getModelData().val = elm.getModelData();
				utils.findItemById(item.getModelData().id,
					todoItemsList).val = elm.getModelData();
				item.$el.removeClass('editing');
				elm.parent.render();
			}

			var completedToggle = new Button({
				id: 'todo-completed',
				selected: completed,
				selectedClass: 'completed'
			}).on('click', function () {
					completed = !completed;
					item.getModelData().completed = completed;
					utils.findItemById(item.getModelData().id,
						todoItemsList).completed = completed;
					this.toggle();
					item.$el.toggleClass('completed', completed);
					todosModel.update();
					todosModel.set(utils.getItemsToDisplay(todoItemsList, displayFilter.filter));
				});

			item.add(completedToggle);

			var itemText = new Label({
				id: 'todo-item',
				text: itemModel.get()
			}).on('dblclick', function (e) {
					this.setVisible(false);
					editItem.setVisible(true);
					item.$el.addClass('editing');
				});
			item.add(itemText);

			var removeTodoVisible = false;
			item.on('mouseenter', function () {
				removeTodoVisible = true;
				removeTodo.render();
			}).on('mouseexit', function () {
				removeTodoVisible = false;
				removeTodo.render();
			});

			var removeTodo = new Button({
				id: 'todo-remove',
				isVisible: function () {
					return removeTodoVisible;
				}
			}).on('click', function (e) {
					todosModel.set([]);
					var i = todoItemsList.length;
					while (i--) {
						if (todoItemsList[i].id === item.getModelData().id) {
							todoItemsList.splice(i, 1);
							todosModel.set(utils.getItemsToDisplay(todoItemsList, displayFilter));
							break;
						}
					}
				});

			removeTodo.setVisible(false);
			item.add(removeTodo);
			item.add(editItem);

			if (item.getModelData().completed) {
				item.$el.toggleClass('completed',
					true);
			}
		}
	});

	var todos = new Container({
		id: 'todos',
		children: [
			todosList,
			toggleAll
		],
		isVisible: function () {
			return this.visible = todoItemsList.length > 0;
		}
	});

	todosModel.subscribe(function () {
		todos.render();
	});

	return todos;
}
```

This file implements the todo list. It is composed of three main parts, the main section itself, marked with the `todo` id and attached to a `Container`, the `toggle-all` checkbox, attached to a `Button` and the `todo-list` list, attached to a `Repeater`. Lets take a look at each of them separately; since the `todo-list` concentrates most of functionality, lets start there.

##### **`todosList`**
First, lets define how the list should behave. Each row displays one todo item. On the left side of each row, there is a checkbox that allows the user to mark the item as done. Upon hovering over the item, a button pops up allowing to remove the item from the list. When a row is double clicked, it should switch to edit mode and display an input box to allow the user to edit the contents of the item. Pressing the enter key, or leaving the edit box should save the contents and switch the row back to display mode. 

Each of this operations is handled by a component added to the `Repeater` inside the `onItemRender` method. 

######**`editItem`**
The edit box displayed in _edit mode_.  The component also registers two event handlers, `keyup` to capture the enter key press and `blur` event, to capture focus loss. Insite the event handler's bodies, the `editTodoItem` function is called, that records and stores the change to the item.

######**`completedToggle`**
This marks the element as done. It is set to `selected` based on the value of the `completed` flag,  the checkbox will be either selected or not depending on the state of the flag. The component registers the `click` event, where the logic to mark/unmark an item is implemented, It also adds the `completed` css class to the row item, by directly accessing the _jquery_ wrapped dom element. Finally it calls the `update` method on the `todosModel` model, which will call the registered observers - in this case it will cause the footer to re-render.

######**`itemText`**
The todo item text that is shown in _display mode_. This is the label that displays the value of the todo item. The logic to switch to _edit mode_ is implemented in the `dblclick` event handler. First, the `Label` is hidden by calling `setVisible(false)`, next the `editItem` is set to visible by calling its `setVisible`, lastly the `editing` class is added to the row by directly manipulating the dom object.

######**`removeTodo`**
The button to remove the row from the list. First the list is cleared with `todosModel.set([]);` next, the item to remove is looked up and deleted from the `todoItemsList`. Finally the model is updated with the new values with `todosModel.set(todoItemsList);`. Lastly, the `todos` container is re-rendered, this causes the visible and enabled states to be readjusted based on the values returned by the `isVisible` method, in this case it will show/hide the `toggle-all` element.

#####**`toggleAll`**
Clears or sets the completed checkbox for all the elements in the list. 

#####**`todos`**
This is the main container for this section. It groups the other two components, `toggleAll` and `todosList`. This `Container` is mainly used to control visibility of its children so that it is easy to show/hide the list and the toggle all checkbox, depending on the current state of the view.


#### **`footer-component.js`**

```javascript
module.exports = function (todosModel, todoItemsList, displayFilter) {
	'use strict';

	var Alicatejs = require('alicatejs');
	var Container = Alicatejs.Container;
	var Model = Alicatejs.Model;
	var Label = Alicatejs.Label;
	var Component = Alicatejs.Component;

	var utils = require('./utils');
	var constants = require('./constants');

	function setActiveClass(active) {
		for (var i in footer.children) {
			footer.children[i].$el.removeClass('selected',
				true);
		}

		active.$el.addClass('selected');
	}

	var all = new Component({
		id: 'all'
	}).on('click', function () {
			todosModel.set(todoItemsList);
			setActiveClass(this);
			displayFilter.filter = constants.SHOW_ALL;
		});

	var active = new Component({
		id: 'active'
	}).on('click', function () {
			todosModel.set(utils.getByState(todoItemsList, false));
			setActiveClass(this);
			displayFilter.filter = constants.SHOW_ACTIVE;
		});

	var completed = new Component({
		id: 'completed'
	}).on('click', function () {
			todosModel.set(utils.getByState(todoItemsList));
			setActiveClass(this);
			displayFilter.filter = constants.SHOW_COMPLETED;
		});

	var clear = new Component({
		id: 'clear',
		isVisible: function () {
			return utils.countItems(todoItemsList, true) > 0;
		}
	}).on('click', function () {
			todosModel.set([]);
			var len = todoItemsList.length;
			while (len--) {
				if (todoItemsList[len].completed === true) {
					todoItemsList.splice(len, 1);
				}
			}

			todosModel.set(utils.getItemsToDisplay(todoItemsList,
				displayFilter.filter));
			footer.render();
		});

	var remaining = new Label({
		id: 'left',
		model: new Model({data: 0}),
		onPreRender: function () {
			this.model.data = utils.countItems(todoItemsList, false);
		}
	});

	var pluralize = new Label({
		id: 'pluralize',
		model: new Model(),
		onPreRender: function () {
			var active = utils.countItems(todoItemsList);
			this.model.data = active < 1 || active > 1 ? 'items' : 'item';
		}
	});

	var footer = new Container({
		id: 'footer',
		isVisible: function () {
			return this.visible = todoItemsList.length > 0;
		},
		children: [
			all,
			active,
			completed,
			clear,
			remaining,
			pluralize
		]
	});

	todosModel.subscribe(function () {
		footer.render();
	});

	return footer;
}
```

This file implements the footer section. This section implements the filtering of the todo list; it allows the user to display items by _All_, _Active_ and _Completed_; as well as display the count of active items; and allows to clear completed items.

###### **`all`**, **`active`** and  **`completed`**
These three components are very similar in their implementation so I'm going to give a general overview of how they are implemented.  Since we're not interested in manipulating the underlying markup elements beyond the visibility and capturing the `click` events we use the raw `Component` class. In the body of the `click` event, the `todosModel` is reset to the desired view (the helper function `utils.getByState` returns items by their current state, _completed_ or _active_), then the `active` css class is attached to the component to indicate its selected state (the helper function `setActiveClass` takes care of that), lastly the display filter is adjusted to the currently selected filter by setting the `displayFilter.filter` variable.

###### **`remaining`** and **`pluralize`**
These two components take care of displaying the count of active todo items. The `remaining` component displays the count, while `pluralize` switches between the _imem_ and _items_ words. One thing to note about this two components is the use of the `onPreRender` hook. This hook is triggered right before rendering the component, it is useful in cases when you want to manipulate the component right before it is rendered. In this case, the count is adjusted in the `remaining` component, while the word _item_ or _items_ is alternated depending on the current count of active items for the `pluralize` component.

######**`clear`**
This component removes the items marked as completed from the todo items list. It is very similar in nature to other components in this tutorial, but a few things are still worth noting here. First, it is implemented as a raw component class - since we're not interested in manipulating the markup beyond the components visibility and event handling. In the `click` event handler body, we first reset the `todosModel.set([]);` model to an empty list to force it to update. Then `todoItemsList` is iterated and items are removed from it with the use of the `slice` method, after all completed items have been removed, we set the `todosModel` model to the display the items based on the current filter with the use of `utils.getItemsToDisplay(todoItemsList, displayFilter.filter)` helper function. Lastly, we trigger the `footer` container to re-render, which will re-render all its children, which will adjust the footer to display the correct counts, and hide the `clear` component ,since it should only be shown if there are completed items. 

###### **`footer`**
The `footer` is the `Container` for this sections, and again it is used mainly as a grouping mechanism to re-render and adjust the visibility state of its children.

This concludes the tutorial. For more documentation please refer to the alicatejs [wiki](https://github.com/dryajov/alicatejs/wiki). I strongly encourage you to read the [core concepts](https://github.com/dryajov/alicatejs/wiki/Core-Concepts) document, for a more in depth overview of some of alicatejs features.