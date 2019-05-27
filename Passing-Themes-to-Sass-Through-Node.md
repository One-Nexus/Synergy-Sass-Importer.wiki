If using themes, you can expose them to Sass using `Synergy-Sass-Importer` as a middleware. Some setup to your local environment is required to ensure Node exposes your theme's to Sass (as well as to ensure hot-reloading works properly).

> You can alternatively import your themes directly into your Sass files ([learn more](https://github.com/One-Nexus/Synergy-Sass-Importer/wiki#importing-theme-into-sass)

Under-the-hood, `Synergy-Sass-Importer` looks for a `Synergy` object attached to [Node.js's `global` object](https://nodejs.org/api/globals.html#globals_global). The following properties can be added to this `Synergy` object:

<table class="table">
    <thead>
        <tr>
            <th>Property</th>
            <th>Type</th>
            <th>Info</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><a href="#APP"><code>[APP]</code></a></td>
            <td><code>Object</td>
            <td>[Optional] An object to contain the highest level configuration for your project</td>
        </tr>
        <tr>
            <td><a href="#FOUNDATION"><code>[FOUNDATION]</code></a></td>
            <td><code>Object</td>
            <td>[Optional] An object to act as a foundation theme for your theme to be based on</td>
        </tr>
        <tr>
            <td><a href="#THEME"><code>THEME</code></a></td>
            <td><code>(Object|Function)</td>
            <td>Your project's theme (<a href="https://github.com/One-Nexus/Synergy-Sass-Importer/wiki#themes">learn more</a>)</td>
        </tr>
    </tbody>
</table>

In order to pass these values to Node before `Synergy-Sass-Importer` is called will depend on your workflow. If, for example, you are using Webpack, you can do something like:

###### webpack.config.babel.js

```js
import webpack from 'webpack';

import APP from 'PATH/TO/APP.json';
import FOUNDATION from 'PATH/TO/FOUNDATION';
import THEME from 'PATH/TO/THEME';

global.Synergy = {
    APP,
    FOUNDATION,
    THEME
}

// Webpack function
export default function(env) {
    ...
}
```

If you are passing `APP` and `FOUNDATION` objects, and your `THEME` file [exports a function](https://github.com/One-Nexus/Synergy-Sass-Importer/wiki#theme-as-a-function), you can alternatively just pass the `THEME` property and use the [deep-extend](https://www.npmjs.com/package/deep-extend) function like so:

```js
...
// `deep-extend` is already installed as a dependency of Synergy-Sass-Importer
import deepExtend from 'deep-extend';

global.Synergy = {
    THEME: deepExtend({ ...FOUNDATION }, theme({ ...FOUNDATION }), APP.theme)
}
```

...which would achieve the same result. Whilst you may not wish to do this, this is documented to highlight how the `APP` and `FOUNDATION` objects will be used.

### APP

> An object to represent the top-level configuration for your project

If you pass this object, `Synergy-Sass-Importer` will look for a `theme` property, the value of which (assuming the value is an object) will be merged into your theme. This allows you to have a master-override for theme properties (should you wish to override certain properties of all themes).

Under the hood, the `APP` object is used like so (the code has been modified for brevity to demonstrate the use of `APP`):

```js
const APP = Synergy.APP || {};
const FOUNDATION = Synergy.FOUNDATION || {};
const THEME = deepExtend(FOUNDATION, Synergy.THEME(FOUNDATION), APP.theme);

...
```

#### APP.options / APP.Synergy

> An object whose keys will be exposed as global variables in your Sass (with the keys' values as the variables' values)

```js
const APP = {
    theme: theme,
    options: {
        FOO: 'bar',
        ENV: process.env
    }
}
```

...alternatively, instead of assigning properties to a `config` object, you can instead pass them to a `Synergy` object (this opens up the door for things like using your project's `package.json` file, if you dislike hainvg multiple configuration files, in which case `config` would be too generic of a name):

```js
const APP = {
    theme: theme,
    Synergy: {
        FOO: 'bar',
        ENV: process.env
    }
}
```

And set the property on `global.Synergy`:

```js
global.Synergy = {
    APP: APP,
    ...
}
```

...now in your Sass you can access the properties via `$FOO` and `$ENV`:

```scss
@import 'config.js';

@debug $FOO; // 'bar'
@debug $ENV; // value of Node's `process.env`
```

##### Set Global Variables Without Importing Files

Whilst the above `global.Synergy.APP.options` object will only be read when `Synergy-Sass-Importer` is triggered (which only happens when a JSON/JavaScript file is imported), you can still set global Sass variables without having to use Synergy, [using just webpack](https://github.com/One-Nexus/Synergy/wiki/Using-Sass-With-Synergy#using-webpack).

### FOUNDATION

> An object to act as a foundation theme for your theme to be based on

It's possible that your various themes may share many properties which are not prone to changing on a theme-to-theme basis. If this is the case, consider creating a foundation theme on which to base subsequent themes. Unlike regular themes, a foundation theme can only be an object (and not a function that returns an object). These values can be exposed to your themes when your theme [exists as a `function`](https://github.com/One-Nexus/Synergy-Sass-Importer/wiki#theme-as-a-function) (they will be supplied via the `theme` argument, which the theme function itself mutates, allowing you to access new theme values from [within the theme itself](https://github.com/One-Nexus/Synergy-Sass-Importer/wiki#theme-as-a-function)).

Under the hood, the `FOUNDATION` object is used like so (the code has been modified for brevity to assume that `Synergy.THEME` will be a function):

```js
const FOUNDATION = Synergy.FOUNDATION || {};
const THEME = deepExtend(FOUNDATION, Synergy.THEME(FOUNDATION));

...
```

### THEME

> Your project's theme ([learn more](https://github.com/One-Nexus/Synergy-Sass-Importer/wiki#themes))

##### Theme as an Object

If your theme is an object (e.g your theme exists as a JSON file, or a JavaScript file which exports an object) and you are using webpack, the simplest way to ensure the values way will be exposed to Sass is:

###### CommonJS

```js
global.Synergy = {
    THEME: require('PATH/TO/THEME.json')
}

var webpack = require('webpack');

module.exports = {
    ...
}
```

###### ES6

```js
import webpack from 'webpack';
import THEME from 'PATH/TO/THEME.json';

global.Synergy = { THEME }

export default function(env) {
    ...
}
```

[`APP`](#APP) and [`FOUNDATION`](#FOUNDATION) can also optionally be suplied to `global.Synergy` as normal.

##### Theme as a Function

If your theme exists as a function, it must return an object. It can take an optional argument of `theme`. Under the hood, `THEME` works with [`FOUNDATION`](#FOUNDATION) and [`APP`](#APP) like so:

```js
const APP = Synergy.APP || {};
const FOUNDATION = Synergy.FOUNDATION || {};
const THEME = deepExtend(FOUNDATION, Synergy.THEME(FOUNDATION), APP.theme);

...
```

As the `THEME` function mutates the `FOUNDATION` object ([`Synergy.FOUNDATION`](#foundation)), which is supplied to `THEME`, you can access properties of the theme (and properties from `FOUNDATION`) from within the theme itself ([learn more](https://github.com/One-Nexus/Synergy-Sass-Importer/wiki#theme-as-a-function)).

### Hot-Reloading

Using Webpack and Webpack Dev Server, if you utilise hot-reloading you will want your app's styles to recompile whenever you save your theme or module's configuration. This means that you must update the `global.Synergy` object before your app re-compiles. [Webpack Hooks](https://webpack.js.org/api/compiler-hooks/#compile) are a good solution for this (particularly the `compile` hook). 

In addition to this, your theme and config files must be deleted from [Node's `require.cache`](https://nodejs.org/api/modules.html#modules_require_cache). `Synergy-Sass-Importer` handles the deletion of your config file, but you must handle the deletion of the theme file yourself (which is trivially easy to do as seen in the following example).

A full example of a `server.js` file to handle all of this might look like:

```js
require('@babel/register')();

const webpack = require('webpack');
const webpackDevServer = require('webpack-dev-server');
const webpackConfig = require('./webpack.config.babel').default();

const compiler = webpack(webpackConfig);

compiler.plugin('compile', () => {
    const APP = requireUncached('./src/app.json');
    const FOUNDATION = requireUncached('./src/foundation');
    const THEME = requireUncached(`./src/themes/${APP.THEME_NAME}`).default;

    global.Synergy = { APP, FOUNDATION, THEME }
});

new webpackDevServer(compiler, {
    publicPath: webpackConfig.output.publicPath,
    hot: true,
    contentBase: './dist',
    historyApiFallback: true
}).listen(3000, 'localhost', function(error, result) {
    if (error) {
        return console.log(error);
    }

    console.log('Listening at http://localhost:3000/');
});

function requireUncached(module){
    delete require.cache[require.resolve(module)];
    return require(module);
}
```

> _if all this seems like too much, consider using [JavaScript and Polymorph](https://github.com/One-Nexus/Synergy/wiki/Styling-Modules#styling-a-module-with-javascript) to handle your modules' styles instead of Sass_