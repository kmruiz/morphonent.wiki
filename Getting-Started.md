morphonent is bundled as a single ES module that can be loaded on the browser. However, for production use, you probably would like to bundle your own application with morphonent, so it's a single small download for your customers.

The library itself is not opinionated on how you design your application, however it aims to promote immutability, polymorphism and event driven architectures. We won't cover all topics on this tutorial, but after a few minutes and a cup of coffee, you will be ready to write your own application with morphonent from scratch.

## Bootstrapping your application

morphonent is not going to forbid you choosing the tools you like: you can use it with any bundler that supports ES modules. However, for this tutorial, we will be using webpack.

For building your own application, let's start from the beginning. We are going to create a new project with yarn. We are going to use yarn on the entire tutorial, but feel free to use npm if you are more comfortable with it.

```sh
$> mkdir my-awesome-app
$> cd my-awesome-app
$> yarn init
```

We are going to need webpack and morphonent, so let's install both of them.

```sh
$> yarn add -D webpack webpack-cli webpack-dev-server
$> yarn add morphonent
```

We are going to assume some basic configuration so we can move forward. Create a file named `webpack.config.js` and paste the following configuration:

```js
var path = require('path');

module.exports = {
	entry: path.join(__dirname, 'app', 'index.js'),
  output: {
    filename: path.join('main.js')
  },
  devServer: {
    contentBase: path.join('dist'),
    compress: true,
    port: 9000,
  }
};
```

Open your `package.json` and add the following scripts:

```js
"scripts": {
...
    "build": "webpack --config webpack.config.js",
    "start": "webpack-dev-server --config webpack.config.js"
...  
},
```

Create a folder named `dist` and add the following `index.html` file inside:

```html
<html>
    <head>
        <script src="main.js"></script>
    </head>
    <body>
    </body>
</html>
```

*webpack* will be compiling the file located at `app/index.js` so let's create it with a simple skeleton:

```js
import { renderOn, element } from 'morphonent'

function helloWorld() {
    return element('div', {}, 'Hello World!')
}

window.onload = () => {
    renderOn('body', helloWorld)
}
```

Now if we start webpack:

```sh
$> yarn start
```

and if we open the browser in `http://localhost:9000/` we will see our first hello world application!

## Creating our first component

In morphonent, components are just normal functions that return elements. An element is anything that can be eventually rendered:

* a DOM tree built with the `element` function.
* a string
* a transition
* an array of elements
* a promise

So let's start creating a component that will create a button and let's render it inside the body of the document:

```js
function button(text) {
    return element('button', {}, text)
}

window.onload = () => {
    renderOn('body', button("Hello World!"))
}
```

## Interacting with components

However, a button that does nothing is not really useful. Let's make a button that will count the number of times it has been clicked.

Let's change our button component to receive as a parameter the number of times it has been clicked and change the content as needed:

```js
function button(times) {
    return element('button', {}, "This button has been clicked " + times + " times")
}

window.onload = () => {
    renderOn('body', button(0))
}
```

Now, let's add an event handler to the button. Event handlers are named like DOM event handlers, so you won't need to learn anything new nor remember special conventions. If you want to handle a click, `onclick` is your event handler.

In morphonent, components do not mutate when they receive new events. What they suffer is a transformation: they become other components. The other component can be of any type. Let's see an example, so it's more clear:

```js
function button(times) {
    return element('button', { onclick: () => button(times + 1) }, "This button has been clicked " + times + " times")
}
```

Now if you click on the button you will see how the counter increases. As mentioned before, components do not mutate but become other components. What you actually do is, whenever there is a change (usually triggered by DOM events, but there are other ways) the event handler will return the new component that will be rendered. It doesn't need to be the same component to work.

Let's make a bit more complex change. When we arrive to 10 clicks, we will show a game over message. Let's start with our game over component:

```js
function gameOver() {
    return element('h1', { }, 'Game over! You won!')
}
```

This component is still not used, but it's define. Let's change our button so it transforms to this gameOver component when we click 10 times:

```js
function button(times) {
    function onclick() {
        if (times + 1 === 10) {
            return gameOver()
        } else {
            return button(times + 1)
        }
    }

    return element('button', { onclick }, "This button has been clicked " + times + " times")
}
```

Now, if you play a bit with the button and click 10 times, it will become a gameOver component!

> **Fun Fact**: Event handlers are also components, as they are functions that receive parameters 
> (the event that happened) and return an element. 