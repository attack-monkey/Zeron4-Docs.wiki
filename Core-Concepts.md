This page covers the core concepts of Zeron:

- Templates
- Components
- Event Binding
- Inputs
- Store / State API
- Routing

## Javascript templating

Templates in Zeron are just javascript strings... or template strings

As in...

```javascript

export const myTemplate = `<h1>hello world<h1>`;

```

Templates can therefore be functions that return a string...

```javascript

export function myTemplate (input) {
  return `<h1>${input.message}<h1>`;
}

```

> When using an editor like vscode, you can easily switch the language detection to html, allowing for all the same auto-complete features that you'd get with a `.html`.

## Components

A component module consists of an exported `render` function that returns an inner `component`.

The inner `component` takes a name and a template.

```javascript

export function render() {
  return component('my-component', `<p>hello world</p>`);
}

```

`component` among other things mounts the rendered template into a parent DOM node.

Components need to be registered in `preload-components.ts`, like so...

```javascript

import { preLoadComponents } from 'zeron';

export function preload() {
    preLoadComponents({
        'my-component': import('./src/components/my.component')
    });
}

```

Now we are able to call this component from the template of another component...

```javascript

export function render() {
  return component('another-component', `
    <h1>Look out below</h1>
    <my-component></my-component>
  `);
}

```

Multiple instances can exist by assigning them an `id`.

```html

<my-component id="my-component-1"></my-component>
<my-component id="my-component-2"></my-component>

```

In fact, even a single component instance with no id specified, will get assigned an id (matching the component name).

Eg.

```html

<my-component></my-component>

```

is actually the same as

```html

<my-component id="my-component"></my-component>

```

If we want to pass different parameters into each instance, we can do so like this...

```html

<my-component id="my-component-1" data-params="{'x': 42}"></my-component>
<my-component id="my-component-2" data-params="{'x': 37}"></my-component>

```

> Note: that since the html attributes are enclosed with double quotes, `data-params` expects an object defined with single quotes. This is known as 'params syntax'.

### Convert an object to params syntax

```javascript

const dataParams = paramify({
  some: 'data'
});

export function render() {
  return component('another-component', `
    <h1>Look out below</h1>
    <my-component data-params=${dataParams}></my-component>
  `);
}

```


```

For complex objects that contain single and double quotes or html tages - use `encode` + `data-params-encoded`...

```javascript

const dataParamsEncoded = encode({
  some: 'data y\'all - "yippee" ',
  someHtml: `<h1>hello world</h1>`
});

export function render() {
  return component('another-component', `
    <h1>Look out below</h1>
    <my-component data-params=${dataParamsEncoded}></my-component>
  `);
}

```

The params object is passed into the component's render function and also includes an `instance` property, which is collected from the id.

eg. `<my-component id='my-instance'></my-component` will pass through an `instance` property of 'my-instance' via the `params` object... even if `data-params` hasn't been defined.

The `component` function takes a name and a template. The name actually defines where in the DOM the component will mount to. The passed in instance property can therefore be used to instruct the component to mount into the DOM node matching that id.

eg.

```javascript

export function render(params) {
  return component(params.instance, `<p>hello world</p>`);
}

```

If `params.instance` = 'my-instance', then the rendered component is mounted into `< ... id="my-instance"></...>`

## Viewport component

If you followed the getting started guide, you should already have a viewport component located in src/components/viewport/viewport.component.ts

There is also an associated template that is imported into the component.

This is where you can begin to add components to build out your application.

## Events

To give components dynamic behavior we bind functions to events.

To do this we:

- bind events to functions using `data-on`
- pass in parameters using `data-params`

E.g.

```javascript

export function render(params) {
  return component(
    params.instance, 
    `
      <p>Greetings...</p>
      <button data-on="{'click': 'sayGreeting'}" data-params="{'greeting': 'hello world'}">
        press me
      </button>
    `,
    {
      bind: {
        sayGreeting: eventParams => console.log(eventParams.greeting)
      }
    }
  )
}

```

The event is also passed in through the eventParams object.

```

{
  event: <eventObject>,
  greeting: 'hello world'
}

```

From the event object we can get the element that the event was triggered from by using `event.target`

### A dynamic input field

To create an input field that updates some text within the same component we can do the following...

```javascript

export function render(params) {
  if (!getState('greeting')) {
    updateState('greeting', 'hello world');
  }
  return component(
    params.instance,
    `
      <display-component></display-component>
      <input type="text" data-on="{'keyup': 'updateGreeting' }" />
    `,
      {
        bind: {
          updateGreeting: async function (eventParams) {
            // get input from node that the event was emitted from
            const newGreeting = getInput(eventParams.event.target);
            // update greeting in state
            updateState('greeting', newGreeting);
            const comp = await loadComponent('display-component');
            comp.render();
          }
        }
      }
  )
}

```

and display-component looks like...

```javascript

export function render() {
  return component('display-component', `<p>${ getState('greeting')}</p>`);
}

```

Here we have used the Store / State API to get and update the State's 'greeting' node.
If 'greeting' hasn't been set yet, we first update it to be 'hello world'.
We display this greeting between the `<p>` tags in the display-component.
From there on, whenever the user types into the text field, the 'greeting' node is updated, and the component is re-rendered.

The finer detail...

### getInput
We use the getInput() utility to get the user input and escape it - so no malicious user input makes it to our functions.

### Store / State API

The Store / State API keeps state separated from components.
In Zeron components should remain stateless and only use state passed in as a paramater or from getState.

### (Re) rendering components

We have the display-component encapsulated in it's own component.

This is so we can just re-render the display component, and not the component with the input in it.
If we re-rendered the component with the input field - the input field would lose focus.

To re-render the component instance we load the component and call it's render function.

e.g.

```javascript

const comp = await loadComponent('display-component');
comp.render();

```

If the component needs params passed in, this can just be done via `comp.render(params)`.

> IMPORTANT - While a component's render function takes a `params` object - be careful not to overuse this functionality. If many other components call the component and you decide to change the required params, all the callers will have to be updated. This can be tedious. Usually state information is stored using the State / Store API as this separates state from function.

## Routing

Zeron uses push state routing, which is set up in index.ts by wrapping the viewport-component in an onRouteChange function.
In the app replace `<a>` tags with `<zeron-a>` tags

```html

<zeron-a href="/about">click me</zeron-a>

```

Then to handle the routing...

```html

<div id="main-router" component="main-router"></div>

```

And the router component...

```javascript

export function render(params) {
  const route = urlSegments(); // breaks the url into an array of url segments
  const componentToLoad = router(route);
  return component(params.instance, componentToLoad);
}

function router(route) {
  return route[1] === 'about' ? 
    `<div id="about-component" data-component="about-component"></div>` :
    `<div id="home-component" data-component="home-component"></div>`
}

```