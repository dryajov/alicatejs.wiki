### Motivation
With the advent of new and evermore complex javascript frameworks, we've seen an explosion of templating engines. I believe
that templates are a simplistic solution to a complex problem, and it introduces more problems that it solves.

Some problems with templates are:

- Foreign syntax.
    - Doesn't integrate well with existing target language and as such is not easily debuggable
- It's the wrong level of abstraction.
    - With some templates featuring a complete set of branching statements,
      your view logic ends up spilled all over the place, making it difficult to
      follow and maintain

### How does alicatejs solve this problems?

With alicatejs, all the logic from the template is gone. This is accomplished by attaching behaviors to HTML elements
and controlling the rendering of the elements from the code. This is in turn accomplished by marking some of the desired elements with
the `data-aid` attribute that the framework picks up and makes available in the code as alicatejs components. The components are sufficiently
abstract as to be able to attach to a range of similar HTML elements, and at the same time sufficiently concrete as to
not to allow creating invalid markup.

#### Markup fragments
One of the core principles of alicatejs is the complete absence of logic from the markup. This is accomplished by attaching behaviors to markup elements marked with the `data-aid` attribute. When the framework encounters such an element, it looks it up in its component tree and associates the component with that element, from then on, it is possible to manipulate the state of the markup element from the code.

```html
<div data-aid="hello">[THIS WILL BE REPLACED]</div>
```

The div in the above example will be populated with some data provided by a component that has been bound to it.

There is nothing more to markup fragments that this, essentially the `data-aid` atribute is the only indication that alicatejs is in any way manipulating the markup.

#### Components
Alicatejs is build around the concept of components as the main building block of the framework. Components are a way of abstracting the complexities of the underlying markup. There are a range of component that map somewhat to dom elements, however, the components are intentionally kept generic so that it is possible to interact with a range of similar markup elements without having to worry about their differences. For example, a `Label` is used to render text, and can do so by attaching to a `<p>`, `<div>`, `<span>` or any other element that is capable of displaying text.

#### Containers and Views
Markup is hierarchical in nature, hence, a way of grouping `Component`s into a tree of objects is required; `Container`s serve that purpose. In general a `Container` would be used to hold one or more components that are to be grouped and controlled together. One of the things that is often done with `Container`s, is controlling visibility of a group of nested objects, setting the visibility on the `Container` propagates to its children, allowing to show/hide complex object trees.

`View`s are a specialization of `Container`s that hold a reference to an unparsed markup fragment, it also initiates the rendering of the object tree.

#### Rendering Views
In order to render a `View`, it has to be `mount()`ed. Mounting a `View` associates it with a location.

```javascript
app.mount('index.html', new TodoView());
```

In the example above, the `TodoView` view is `mount()`ed on the `index.html` location. The view gets rendered when that location is loaded by the browser.  

#### Models
Within the context of the framework, `Model`s encapsulate data that `Component`s consume. In general, a `Component` either consumes data from a `Model` or feeds data to a `Model`. For example, a `Label` would consume data from a `Model`, whereas an `Input` would feed data to a `Model`.

Models are _two-way-bound_, which means that when associated with any `Component`, a change to the model will trigger an update of the `Component`, and vice-versa, an update of the component such as an `Input`, will update the `Model`. As an example, it is possible, and common to share a `Model` with two or more `Components`, such as a `Label` and an `Input`, in which case, every time text is typed into the `Input`, it would automatically get displayed by the `Label`.

To use a model, wrap any kind of object or value with the model, like this:

```javascript
var value = 123;
var model = new Model({data: value});
```

Models are built on top of `Observable`.

#### AlicateApp

The `AlicateApp` serves the purpose of providing core facilities to your applications, such as routing and `View` instantiation, as well as a way of specifying where the application should be rendered on the page.

```javascript
var app = new AlicateApp({
    $selector: '.todoapp',
    templateStore: templates,
    index: 'index.html'
});
```

###### `$selector`
This property accepts a css selector that will be used to lookup the element on the page to attach the app to. Any valid css selector can be used, but keep in mind that if more than one element is matched only the first element will be attached the app.

###### `templateStore`
This is a simple key value store, where html fragments are saved. The store takes the form of:

```javascript
var $templateStore = {};
module.exports = $templateStore;
$templateStore["app/scripts/hello-world/hello-world.html"]='<div data-aid="hello">[THIS WILL BE REPLACED]</div>';
```
It is possible to define the store in the same file where your application is defined, however, it's usually better to put the templates definitions in its own file. It is also desirable to automate the process of defining and populating the template store using some task automation system such as _grunt_ or _gulp_.

###### `index`
This property indicates the default location to serve when the app is `start()`ed.

##### Running an AlicateApp

The method `start()` loads the _default_ location (set by the `index` property when the `AlicateApp` is created), which triggers the rendering of the `View` associated with that location. The `start()` method also takes an alternative location parameter, in which case that location will be loaded instead of the one defined by the `index` property.

It is important to either provide an `index` location, or pass one to the `start()` method, otherwise the application will not render anything.

#### Core Components

Alicatejs provides a set of core components, that should be enough to implement complex UI interfaces. As mentioned above, the components are intentionally kept small and generic to allow working with the widest possible range of markup elements, without being concerned with their underlying differences. The components offered out of the box are:

##### Label
A label is used to print a text in a markup element that supports text output. Use the `text` property to set the contents to be displayed. In addition it supports simple text interpolation based on the info stored in the model:

```javascript
  new Label({
  id: 'my-label',
  test: "Hello {firstName} {lastName}"
  model: new Model({data: {
      firstName: "John",
      lastName: "Doe"
   }})
});
```
	    
#####Button 
This is an actionable component, that can be attached to an `<input>`, with type `checkbox`, `radio` and `submit`, and `<button>` markup elements. `Button` extends `Label`, hence everything described above regarding text output, applies here to.

* `selected` used to indicate if the button is selected. Can be set when the component is instantiated, to indicate the button's selected state. 
* `selectedClass` a css class applied to the element when the button's state is set to selected. 
```javascript
	var button = new Button({
			id: 'my-button',
			selected: isSelected,
			selectedClass: 'selected',
			text: "Click me, im a button!"
		});
```
##### Image 
Wrapps an `<img>` markup element. Use the `src` to set the location of the image.

##### Input
An input component is used to capture input from markup elements such as `<input>` with type `text` and `<textarea>`. This component will set its contents on an associated `Model`. The `input` event is used to trigger the data capture, so every time a change in the contents of the markup element is detected, the underlying model will be updated, and all registered observers of that model will be updated.
```javascript
	var inputModel = new Model();
	var input = new Input({
		id: 'my-input',
		model: inputModel
	});
```

##### Repeater
Iterates over a list of elements and calls its `onItemRender` each time. This is used to generate a repeating sequence of components, such as a list of `<li>` items. It expects either a model that returns an array, or an array of items to iterate over. The `onItemRender` method is be called with a `Container` instance as its argument for each element of the array, with its model being the current element being iterated over. It is expected that any nested `Component`s are added to the passed in `Container` instance via the `add` method.
```javascript
new Repeater({
		id: 'my-list',
		model: [1, 2, 3, 4, 5],
		onItemRender: function (item) {
			item.add(new Label({
				id: 'my-label',
				text: 'This is item ' + item.getModelData()
			}));
		}
	});
```

##### Select
Represents a drop-down markup element. 
```javascript
   var dropdown = new Select({
       id: 'select',
       model: ["one", "two", "three"],
       selected: selectedDropDownModel.get().val
   }).on('change', function (event) {
           selectedDropDownModel.set({val: event.target.value});
       }),
```
#### View
A `Container` that renders its associated markup fragment. The `templateName` property is the name of a template fragment that is used as the key to lookup its markup fragment in the `templateStore`. Views can contain `Component`s,  `Container`s as well as other `Views`.

```javascript
View.extend({
  templateName: 'hello-world.html',
  children: [
      new Label({
          id: 'hello',
          text: 'Hello World from Alicate!!'
      })
  ]
});
```

In addition to those, `Component` can be utilized to attach event handlers as well as control the visible and enabled states of a component.

#### Event handling
Alicatejs exposes the DOM event sub-system and allows you to register for any DOM event with the `on` method. You should be able to use events in _alicatejs_ as you would in _jquery_; or as if working directly with the _DOM_. Inside the event handler's body `this` is set to the component instance on which the event is registered, however, you're still able to access the jquery wrapped DOM element through the `$el` property.

```javascript
var comp = new Component({
   id: 'my-component',
   $el: $('<div>')
}).on('click', function(){
   this.$el.text('I've been clicket!');
});
```