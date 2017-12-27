DataEntry is a forms validation library implementing Promise based validation of fields.
One of its main objectives is to enable the implementation of validation and formatting strategies that are consistent across whole applications. To achieve this objective, DataEntry is designed to:
* support both global validation rules and rules defined when instantiating a DataEntry
* enable the definition of validation and formatting schema in a declarative way
* unify the code that decorates the fields, marking them in valid, invalid or neutral state

This is both to avoid code repetition and to avoid tedious operations like implementing the validation code in every single view, which doesn't scale well when many people work on different parts of an application.

The library is designed to clearly separate functions that do business logic from classes that read / write values and mark fields as valid or invalid. See [Core classes and design](https://github.com/RobertoPrevato/DataEntry/wiki/Core-classes-and-design) for more information.

DataEntry can be used installing npm package or downloading distribution files.

## Use with distribution files
DataEntry library can be used downloading and using distribution files, in `distribution` folder.
```html
<script src="dataentry.js"></script>
```

**Only import one of the JavaScript files**, as each of them includes the core classes and is designed to be used independently. Programmers who prefer to let other frameworks handle DOM manipulation (such as Vue.js, React or Knockout) should either use `dataentry.js` and implement their own classes for decorator and marker ([see classes documentation](https://github.com/RobertoPrevato/DataEntry/wiki/Core-classes-and-design)) or evaluate and try to use the built-in `dataentry-context.js` file. While programmers who don't mind having the library handling DOM manipulation and setting event handlers, can use `dataentry-dom.js` and `dataentry.css` files.

|         File         |                                                        Description                                                        |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| dataentry.js         | Core classes only: DataEntry, Validator and Formatter (require custom implementation of _harvester_ and _marker_ objects) |
| dataentry-dom.js     | Core classes with built-in features involving DOM manipulation                                                            |
| dataentry-context.js | Core classes with built-in features to work with in-memory objects only                                                   |
| dataentry.css        | Css rules for built-in DOM classes                                                                                        |

## Install using npm
DataEntry library can be installed using npm ([npm page](https://www.npmjs.com/package/dataentry)).
```bash
npm install dataentry
```

Modules can then be imported using CommonJS syntax:
```js
var DataEntry = require("dataentry")
var DataEntryDom = require("dataentry/dom")
// var DataEntryContext = require("dataentry/context")
```

Or ES6 import syntax:
```js
import DataEntry from "dataentry"
import DataEntryDom from "dataentry/dom"

// example of configuration to use built-int methods for DOM manipulation:
DataEntry.configure({
  marker: DataEntryDom.DomMarker,
  harvester: DataEntryDom.DomHarvester,
  binder: DataEntryDom.DomBinder
})
```

Example using built-in methods completely abstracted from DOM manipulation:
```js
import DataEntry from "dataentry"
import DataEntryContext from "dataentry/context"

// example of configuration to use built-int methods without DOM manipulation:
DataEntry.configure({
  marker: DataEntryContext.ContextMarker,
  harvester: DataEntryContext.ContextHarvester
})
```

## Objectives
The objectives of the DataEntry library are:
* to enable the implementation of application-wide validation strategy: centralizing the logic that displays error messages, marks fields in valid or invalid state, and applies validation and formatting rules
* to simplify the definition of asynchronous validation rules (for example, rules involving AJAX requests)
* to provide a simple way to define new validation and formatting rules
* to support definition of validation and formatting criteria in a declarative way
* to also be suitable for Node.js servers and desktop applications implemented with Electron (not only web applications)

## Features
* ES6 source code
* Unit tested source code
* Promise based validation of fields and forms
* automatic decoration of fields (valid state, invalid state, neutral)
* logic to define validation rules
* logic to define formatting rules
* logic to apply pre-formatting rules (formatting to be applied upon field focus)
* logic to define constraints (disallow certain inputs, e.g. only positive integer values, only letters, .etc)
* good documentation, in [GitHub wiki](https://github.com/RobertoPrevato/DataEntry/wiki)
* raised exceptions include a link to [GitHub wiki](https://github.com/RobertoPrevato/DataEntry/wiki/Errors), with instructions on how they can be resolved

## Pluggable design
The library is designed to clearly separate functions that do business logic from classes that read / write values and mark fields as valid or invalid. See [Core classes and design](https://github.com/RobertoPrevato/DataEntry/wiki/Core-classes-and-design) for more information.

### Promise based validation
See the dedicated wiki page, about [validation schema and use of promises](https://github.com/RobertoPrevato/DataEntry/wiki/Promise-based-validation).