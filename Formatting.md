Formatting rules in the DataEntry library are functions that are called after successful validation of a field, to format the value inputted by the user.

A simple example, is a required field, that is automatically formatted to be trimmed, and to replace multiple spaces "   " into single spaces " ".
```javascript
    var dataentry = new Forms.DataEntry({
      element: document.getElementById("test-form"),
      schema: {
        name: {
          validation: ["required"],
          format: ["cleanSpaces"] // trims and removes multiple spaces after successful validation
        }
      }
    });
```

Formatting rules can be defined:
* explicitly
* implicitly

## Explicit formatting
Formatting can be declared explicitly inside each dataentry schema, for example:
```javascript
      schema: {
        name: {
          validation: ["required"],
          format: ["cleanSpaces"] // trims and removes multiple spaces after successful validation
        }
```

## Implicit formatting
If the DataEntry `allowImplicitFormat` option is true, then formatting rules are implicitly set when a validation rule has a name that matches the name of a formatting rule. For example:
```javascript
      schema: {
        year: {
          validation: ["phone"]//the field will accept only integers
        },
```
And a `phone` formatting rule was defined:
```javascript
    var setValue = Forms.Formatting.SetValue;

    //custom phone formatter:
    Forms.Formatting.Rules.phone = {
      fn: function (field, value) {
        if (!value) return;
        var parts = value.replace(/\s/g, "").match(/[0-9\+]{1,3}/g);
        if (parts) {
          setValue(field, parts.join(" "));
        }
      }
    };
```