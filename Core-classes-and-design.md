## Core classes
DataEntry, Validator and Formatter are core classes, providing Promise based validation of forms and fields, logic to format values and localize error messages. These classes are abstracted from DOM manipulation and must be coupled with other classes that implement methods to retrieve and set values from a source, and decorate objects with validation state. For example, with built-in DOM classes to operate on HTML, or Context classes to operate on objects in memory.

|   Class   |                                  Description                                  |
| --------- | ----------------------------------------------------------------------------- |
| DataEntry | Coordinates validation, formatting and decoration of fields                   |
| Validator | Provides methods to validate fields using validation chains and sets of rules |
| Formatter | Provides methods to format values using sets of rules                         |

## DOM classes
Classes that provide built-in features that involve DOM manipulation, such as:
* automatic decoration of valid and invalid fields with CSS classes and information displayed using HTML elements
* automatic event handlers for validation of fields, on blur event
* formatting of values on focus (before the user starts editing, such as removing leading zeroes from zero-filled values during editing)
* constraints on keypress, to disallow certain kinds of input
if these classes and can be coupled with implementations, to operate only on plain objects in-memory.

|    Class     |                  Description                   |
| ------------ | ---------------------------------------------- |
| DomHarvester | Gets and sets values through DOM manipulations |
| DomDecorator | Decorator                                      |
| DomBinder    | Built-in event handlers                        |

## Context classes
Classes that provide built-in features to read and write values and store validation results inside objects, in-memory.

|      Class       |              Description               |
| ---------------- | -------------------------------------- |
| ContextHarvester | Gets and sets values inside objects    |
| ContextDecorator | Sets validation results inside objects |