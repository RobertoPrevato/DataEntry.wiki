Constraints in the DataEntry library are functions that are called on `keypress`, and disallow to input certain values. They are well supported on desktop browsers, but likely to require special attention for mobile devices.
An example of constraint, is one that doesn't allow to input letters (/[a-zA-Z]/) in a field that is supposed to accept only digits.

By default, the DataEntry object allows to define implicit constraints, that is:
* if a validation rule is specified for a property
* and a constraints with the same name is defined inside the object `Forms.Constraints`, then the constraints function is automatically registered to the keypress event on the fields whose `name` property matches the property name.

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
If the DataEntry `allowImplicitConstraints` option is true, then constraints are implicitly set when a validation rule has a name that matches the name of a constratint. For example:
```javascript
      schema: {
        year: {
          validation: ["integer"]//the field will accept only integers
        },
```

## Useful functions
The DataEntry library offers some useful functions that can be reused when implementing custom constraint rules:
* Forms.Constraints.PermittedCharacters - to be used with a keypress event, it returns a value indicating whether a character or a combination of characters should always be allowed (for example: Ctrl+A to select all, or Ctrl+X to cut)
* Forms.Constraints.ForeseeValue - to be used with a keypress event on a field with `value` property, it returns the value that the field would assume if the event gets through. In other words, it foresees the value that the input field will have after the given keypress event. Useful to support properly paste, cut, or simply keypress validation when more than one character is selected.
* Forms.Constraints.StringFromCode - simple shortcut for String.fromCharCode function
* 
```javascript
    var permittedCharacters = Forms.Constraints.PermittedCharacters,
        stringFromCode = Forms.Constraints.StringFromCode,
        foreseeValue = Forms.Constraints.ForeseeValue;
```

## Define a custom constraint
This example shows how to define a custom constraint for an input field that is supposed to contain only phone numbers:
```javascript
    var setValue = Forms.Formatting.SetValue,
        permittedCharacters = Forms.Constraints.PermittedCharacters,
        stringFromCode = Forms.Constraints.StringFromCode,
        foreseeValue = Forms.Constraints.ForeseeValue;
    
    //custom constraint for phone input
    Forms.Constraints.phone = function (e, c) {
      if (permittedCharacters(e, c)) return true;
      var c = (e.keyCode || e.charCode),
          key = stringFromCode(c),
          valueToBe = foreseeValue(e);
      if (!/^\s*\+?[0-9\s]*$/.test(valueToBe)) return false;
      return true;
    };
```