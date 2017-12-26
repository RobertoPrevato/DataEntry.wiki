In DataEntry, format rules describe how a value must be formatted. Formatted rules can be defined globally or in specific instances of DataEntry.

## TODO: complete this page

The DataEntry library offers a strategy to implement:
* formatting rules to be applied on values, after successful validation
* pre-formatting rules to be applied upon field focus (i.e. when the user starts to edit a field - this is only available only when using built-in classes handling DOM manipulation).

[Demo: example of zero-fill formatting rules.](http://ugrose.com/content/demos/dataentry/formatting-rules.html).

## Global formatting rules
Rules defined in `Formatter.Rules` are common across all instances of DataEntry. Below example demonstrates the definition of new global validation rules.

```js
import DataEntry from "dataentry"

// get reference to Formatter class
const Formatter = DataEntry.Formatter;

Validator.Rules.mustBeFoo = function (field, value) {
  if (value !== "foo") {
    // the value is invalid, return an error object using the getError function from Validator
    return getError("mustBeFoo", arguments);
  }
  // the value is valid, return true
  return true;
}
```

## Instance specific validation rules
Instance specific validation rules can also be defined when creating the instance of DataEntry:
```js
import DataEntry from "dataentry"

// get reference to Validator class and getError utility
const Validator = DataEntry.Validator;
const getError = Validator.getError;

var a = new DataEntry({
  // specify one additional validation rule for the instance of dataentry:
  rules: {
    "mustBeFoo": function (field, value) {
      if (value !== "foo") {
        // the value is invalid, return an error object using the getError function from Validator
        return getError("mustBeFoo", arguments);
      }
      // the value is valid, return true
      return true;
    }
  },
  schema: {
    // the new rule can then be used with multiple fields defined in the dataentry schema:
    "field_a": ["mustBeFoo"],
    "field_b": { validation: ["mustBeFoo"], format: ["trim"] },
    "field_c": ["mustBeFoo"],
  }
})
```

## ES6 class definition
Validation rules can also be defined using the ES6 class syntax, defining new types of DataEntry.

```js
import DataEntry from "dataentry";

// example:
class PaymentsAreaDataEntry extends DataEntry {
  // {...} implement here constructor to extend the rules for this kind of DataEntry
  // alter `this.validator.rules` to add new rules for a class of DataEntry
}
```

## Formatting rules
Formatting rules in the DataEntry library are functions that are called after successful validation of a field (upon `blur`), to format a valid value inserted by the user. The formatted value is written using the implementation of _harvester_ and its method `setValue` (see [Core classes and design](https://github.com/RobertoPrevato/DataEntry/wiki/Core-classes-and-design)).

A simple example is a required field, that is automatically formatted to be trimmed, and to replace multiple spaces "   " into single spaces " ".
```javascript
    var dataentry = new DataEntry({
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