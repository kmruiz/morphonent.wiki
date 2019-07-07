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

and we open the browser in `http://localhost:9000/` we will see our first hello world application!
