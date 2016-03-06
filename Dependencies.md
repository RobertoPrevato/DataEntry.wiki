The DataEntry widget has been written as a re-design of a [previous library](https://github.com/RobertoPrevato/jQuery-DataEntry) that depended upon both Lodash and jQuery, and was using the Deferred object from jQuery. 

The objectives of the new library were:
* remove the dependency from both jQuery and Lodash
* use the native Promise object

Therefore, for newer browsers that implement the native Promise object, the DataEntry widget has only one dependency: a library to implement client side localization, as described in the [dedicated wiki page](https://github.com/RobertoPrevato/DataEntry/wiki/Implementing-localization).

For browsers that don't implement the Promise natively, yet, it is necessary to use a polyfill for Promise compatible with ECMAScript 6 promises, like for example [https://github.com/stefanpenner/es6-promise](https://github.com/stefanpenner/es6-promise).