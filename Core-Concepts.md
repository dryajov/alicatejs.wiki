##### Markup fragments
One of the core principles of alicatejs is the complete absence of logic from the markup. This is accomplished by attaching behaviors to markup elements marked with the `data-aid` attribute. When the framework encounters such an element, it looks it up in its component tree and associates the component with that element, from then on, it is possible to manipulate the state of the markup element from the code.

```html
<div data-aid="hello">[THIS WILL BE REPLACED]</div>
```

The div in the above example will be populated with some data provided by a component that has been bound to it.

There is nothing more to markup fragments that this, essentially the `data-aid` atribute is the only indication that alicatejs is any any way manipulating the markup.

##### Components
Alicatejs is build around the concept of components as the main building block of the framework. Components are a way of abstracting the complexities of the underlying markup. There are a range of component that map somewhat to dom elements, however, the components are intentionally kept generic so that it is possible to interact with a range of similar markup elements without having to worry about their differences. For example, a `Label` is used to render text, and can do so by attaching to a `<p>`, `<div>`, `<span>` or any other element that is capable of displaying text.

##### Containers and Views
Markup is hierarchical in nature, hence, a way of grouping `Component`s into a tree of objects is required; `Container`s serve that purpose. In general a `Container` would be used to hold one or more components that are to be grouped and controlled together. One of the things that is often done with `Container`s, is controlling visibility of a group of nested objects, setting the visibility on the `Container` propagates to its children, allowing to show/hide complex object trees.

`View`s are a specialization of `Container`s, that hold a reference to an unparsed markup fragment, it also initiates the rendering of the object tree.

In order to render a `View`, it has to be `mount()`ed. Mounting a `View` associates it with a location.

```javascript
app.mount('index.html', new TodoView()).start();
```

In the example above, the `TodoView` view is `mount()`ed on the `index.html` location. The view gets rendered when that location is loaded by the browser.  

The method `start()` loads the _default_ location provided when the `AlicateApp` is created, which triggers the rendering of the `View`. The `start()` method also takes an alternative location parameter, in which case that location will be loaded instead of the one defined by the `index` property.

It is important to either provide an `index` location, or pass one to the start method, otherwise the application will not render anything.

##### Models
Within the context of the framework, `Model`s encapsulate data that `Component`s consume. In general, a `Component` either consumes data from a `Model` or feeds data to a `Model`. For example, a `Label` would consume data from the `Model`, whereas an `Input` would feed data to a model.

Models are _two-way-bound_, which means that when associated with any `Component`, a change to the model will trigger an update of the `Component`, and vice-versa, an update of the component such as an `Input`, will update the `Model`. As an example, it is possible, and common to share a `Model` with two or more `Components`, such as a `Label` and an `Input`, in which case, every time text is typed into the `Input`, it would automatically get displayed by the `Label`.

To use a model, wrap any kind of object or value with the model, like this:

```javascript
var value = 123;
var model = new Model({data: value});
```

Models are built on top of `Observable`.

##### AlicateApp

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
