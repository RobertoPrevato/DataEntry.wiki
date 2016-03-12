Constraints in the DataEntry library are functions that are called on `keypress`, and disallow to input certain values. They are well supported on desktop browsers, but likely to require special attention for mobile devices.
An example of constraint, is one that doesn't allow to input letters (/[a-zA-Z]/) in a field that is supposed to accept only digits.

By default, the DataEntry object allows to define implicit constraints, that is:
* if a validation rule is specified for a property
* and a constraints with the same name is defined inside the object `Forms.Constraints`
Then the constraints function is automatically registered to the keypress event on the fields whose `name` property matches the property name.

If this behavior is undesired, it can be disabled globally by configuration:
```javascript
DataEntry.prototype.defaults.allowImplicitConstraints = false;
```

Constraints can be defined:
* explicitly
* implicitly

## Explicit constraints
Constraints can be declared explicitly inside each dataentry schema, for example:
```javascript
      schema: {
        name: {
          validation: ["required"],
          format: ["cleanSpaces"],
          constraint: ["letters"]//allow to input only letters
        },
```

## Implicit constraints
If the DataEntry allowImplicitConstraints option is true, then constraints are implicitly set when a validation rule has a name that matches the name of a constratint. For example:
```javascript
      schema: {
        year: {
          validation: ["integer"]//the field will accept only integers
        },
```