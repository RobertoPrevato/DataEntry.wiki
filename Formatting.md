The DataEntry library offers a strategy to implement:
* formatting rules to be applied on values after successful validation
* pre-formatting rules to be applied upon field focus (i.e. when the user starts to edit a field).

[Demo: example of zero-fill formatting rules.](http://ugrose.com/content/demos/dataentry/formatting-rules.html).

## Formatting rules
Formatting rules in the DataEntry library are functions that are called after successful validation of a field (upon `blur`), to format a valid value inputted by the user.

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

### Explicit formatting
Formatting can be declared explicitly inside each dataentry schema, for example:
```javascript
      schema: {
        name: {
          validation: ["required"],
          format: ["cleanSpaces"] // trims and removes multiple spaces after successful validation
        }
```

### Implicit formatting
If the DataEntry `allowImplicitFormat` option is true, then formatting rules are implicitly set when a validation rule has a name that matches the name of a formatting rule. For example:
```javascript
      schema: {
        phoneNumber: {
          validation: ["phone"]//the field will accept only integers
        },
```
And a `phone` formatting rule is defined inside the `Forms.Formatting.Rules` object.

### Define a custom format rule
This example shows how to implement a custom format rule, for a phone number supporting country prefix:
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

## Preformatting rules
Preformatting rules are formatting rules that are applied on fields upon `focus`. For example, imagine a situation in which a decimal field may contain a "0,0" value, but upon focus this value should be replaced by an empty string "". Or, imagine a "zero-filled" numeric value, like "00000010", that upon focus should be automatically set to "10" before the user starts typing.

Pre-formatting rules can be defined:
* explicitly
* implicitly

### Explicit pre formatting
Formatting can be declared explicitly inside each dataentry schema, for example:
```javascript
      schema: {
        someNumericProperty: {
          validation: ["integer"],
          format: ["zero-fill"],
          preformat: ["zero-unfill"]
        }
```
Where "zero-fill" is defined inside the `Forms.Formatting.Rules` object, and "zero-unfill" is defined inside the `Forms.Formatting.PreRules` object.

### Implicit pre formatting
If the DataEntry `allowImplicitFormat` option is true, then pre formatting rules are implicitly set when a validation rule has a name that matches the name of a pre-formatting rule. For example:
```javascript
      schema: {
        year: {
          validation: ["integer"]//a preformatting rule is defined for "integer"
        },
```

### Define a custom pre-format rule
This example shows how to implement a custom pre-format rule, to remove leading zeros from a value:
```javascript
    var setValue = Forms.Formatting.SetValue;
    
    Forms.Formatting.Rules["zero-fill"] = {
      fn: function (field, value) {
        if (!value) return;
        var ml = field.getAttribute("maxlength");
        if (!ml) throw "maxlength is required for the zero-fill formatter";

        var l = parseInt(ml), original = value;
        while (value.length < l) {
          value = "0" + value;
        }
        if (original !== value) {
          setValue(field, value);
        }
      }
    };

    Forms.Formatting.PreRules["zero-unfill"] = {
      fn: function (field, value) {
        if (!value) return;
        if (/^0+/.test(value))
          setValue(field, value.replace(/^0+/, ""));
      }
    };
```