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