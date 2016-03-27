The DataEntry widget requires:
* A library to implement client side localization: i18n-js or I.js
* Promise native object or a ES6 Promise compatible polyfill

The DataEntry library has been written as a re-design of a [previous library](https://github.com/RobertoPrevato/jQuery-DataEntry) that depended upon both Lodash and jQuery, and was using the Deferred object from jQuery. 

The main objectives of the new library were:
* to remove the dependency from both jQuery and Lodash
* to use the native Promise object

Therefore for newer browsers that implement the native Promise object, the DataEntry widget has only one dependency: a library to implement client side localization, as described in the [dedicated wiki page](https://github.com/RobertoPrevato/DataEntry/wiki/Implementing-localization).

For browsers that don't implement the native Promise yet, it is necessary to use a polyfill for ECMAScript 6 compatible promises, like for example [https://github.com/stefanpenner/es6-promise](https://github.com/stefanpenner/es6-promise).