> A Node-Sass importer to allow for importing of JSON files

* [Overview](#overview)
* [Installation/Setup/Usage](#installationsetupusage)

## Overview

> Sass-JSON-Importer is a fork of [Updater/node-sass-json-importer](https://github.com/Updater/node-sass-json-importer)

The main motivation behind Sass-JSON-Importer is to be able to share configuration between Sass and JavaScript files, to allow UI components to have a single-source-of-truth for their configuration. 

The aim of this fork is to focus on the JSON and not the Sass; when importing a JSON file into Sass, so long as the JSON is valid, it should never break the Sass compiler, and the data should always be readable in the Sass. Other existing solutions don't seem to offer this guarantee. 

## Installation/Setup/Usage

```
npm install --save-dev @onenexus/sass-json-importer
```

### Webpack

###### ES6 Imports

```js
import SassJSONImporter from '@onenexus/sass-json-importer';
```

###### CommonJS

```js
const SassJSONImporter = require('@onenexus/sass-json-importer');
```

###### Configuration

```js
{
    test: /\.scss$/,
    use: [
        {
            loader: 'sass-loader', 
            options: {
                importer: SassJSONImporter
            }
        }
    ]
}
```

### Node.js API

```js
const sass = require('node-sass');
const SassJSONImporter = require('@onenexus/sass-json-importer');

// Example 1
sass.render({
    file: scss_filename,
    importer: SassJSONImporter()
}, (error, result) => {
    // do something with `result`
});

// Example 2
const result = sass.renderSync({
    data: scss_content,
    importer: SassJSONImporter()
});
```

### CLI

```
node-sass /PATH/TO/app.scss --importer=node_modules/@onenexus/sass-json-importer/dist/sass-json-importer.js
```

### Usage

Once your Sass compiler has been setup to use `Sass-JSON-Importer`, you can begin to import JSON files in your `.scss` files.

It's important to note that upon importing a `.json` file into your `.scss` file, the top-level keys become available as variables:

###### /config.json

```js
{
    "foo": "red",
    "bar": {
        "qux": "10px"
    }
}
```

###### /styles.scss

```scss
@import 'config.json';

.fizz {
    color: $foo;
    height: map-get($bar, 'qux');
}
```

###### Output

```css
.fizz {
    color: red;
    height: 10px;
}
```