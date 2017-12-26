In DataEntry, validation rules describe how a value must be validated. Validation rules can be defined globally or in specific instances of DataEntry:

## Global validation rules
Rules defined in `Validator.Rules` are common across all instances of DataEntry. Below example demonstrates the definition of new global validation rules.

```js
import DataEntry from "dataentry"

// get reference to Validator class and getError utility
const Validator= DataEntry.Validator;
const getError = Validator.getError;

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

## Using validation rules
Validation rules are then _used_ in validation schemas (like in example above), to declare the rules for fields by name, or an object with name property:

```js
const dataentry = new DataEntry({
  element: wrapper,
  marker: DomDecorator,
  harvester: DomHarvester,
  schema: {
    name: {
      validation: ["required"],
      format: ["cleanSpaces"]
    },
    year: {
      // this example shows a validation rule used by name and one that requires parameters, used by name
      validation: ["required", { name: "integer", params: [{ min: 1900, max: 2015 }] }]
    },
    "only-letters": ["letters"],
    "policy-read": ["mustCheck"],
    "favored-food": ["required"],
    "force-side": ["required"]
  }
})
```

# Defining validation rules

* [Dynamic validation](https://github.com/RobertoPrevato/DataEntry/wiki/Implementing-validation-rules#dynamic-validation)
* [Defining custom validation rules](https://github.com/RobertoPrevato/DataEntry/wiki/Implementing-validation-rules#defining-a-custom-validation-rule)
* [Defining AJAX validation rules](https://github.com/RobertoPrevato/DataEntry/wiki/Implementing-validation-rules#defining-ajax-validation-rules)
* [Example: email validation rule](https://github.com/RobertoPrevato/DataEntry/wiki/Implementing-validation-rules#example-email-validation-rule)
* [Example: phone validation rule](https://github.com/RobertoPrevato/DataEntry/wiki/Implementing-validation-rules#example-phone-validation-rule)

### Dynamic validation
To implement dynamic validation rules, define the validation as a function that returns validation rules.
```js
  /* dataentry schema */
  schema: {
    propertyOne: {
      //This validation is dynamic
      validation: function () {
        //the function is called in the context of the scope (Angular); or model (Knockout); or form element (basic plugin usage)
        if (someCondition)
          return ["required"];
        //otherwise:
        return ["none"];
      }
    },
    propertyTwo: {
      //This validation is static
      validation: ["required"]
    }
  }
```

### Defining a custom validation rule.
To define a custom validation rule, the **Forms.Validation.Rules** object must be extended:
```js
  //custom rule definition: add a property to the $.Forms.Validation.Rules object
  Forms.Validation.Rules.myCustomRule = {

    fn: function (field, value, forced) {
      if (!value) return true;//return true if the value is empty, because this validation rule is not checking if a required field is filled.

      //return true if the value is composed by 3 digits, followed by an hyphen and then 2 letters
      if (/\d{3}-[a-zA-Z]{2}/.test(value))
        //value is valid
        return true;

      //value is not valid
      return Forms.Validation.GetError(I.t("errors.invalidValue"), arguments);
    }

  };
```

The custom validation rule then can be used inside validation schemas:
```js
  schema: {
    property: {
      validation: ["myCustomRule"]
    }
  }
```

### Defining AJAX validation rules
```js
  //custom rule definition: add a property to the $.Forms.Validation.Rules object
  Forms.Validation.Rules.myAjaxRule = {

    deferred: true, //validation rule is deferred

    fn: function (field, value, forced) {
      return new Promise(function (resolve, reject) {
        
        //for example, an ajax request created using jQuery:
        //
        $.ajax({
          url: "Validation/MyValidationMethod",
          type: "POST",
          data: {
            value: value
          }
        }).done(function (data) {
          //support the response to be a boolean
          if (data === true)
            return resolve({ field: field });
          if (data === false)
            data = { error: true };
          data.field = field;
          if (data.error) {
            //define here the error message that you want to use
            data.message = data.message || I.t("errors.invalidValue");
            reject(data);
          } else {
            resolve(data);
          }
        });
      });
    };
  }
```

The custom validation rule can then be used inside validation schemas:
```js
  schema: {
    property: {
      validation: ["myAjaxRule"]
    }
  }
```

## Example: email validation rule
This example shows how to implement an email address validation rule:
```javascript

    var getError = Forms.Validation.GetError, localizeError = Forms.Validation.LocalizeError;
    var S = Forms.Utils.String;
    //add email validation rule:
    Forms.Validation.Rules.email = {
      fn: function (field, value, forced) {
        if (!value) return true;
        //validate trimmed value
        value = S.trim(value);
        var limit = 40;
        var rx = /^(([^<>()[\]\\.,;:\s@\"]+(\.[^<>()[\]\\.,;:\s@\"]+)*)|(\".+\"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,}))$/;
        if (!value.match(rx) || value.length > limit) {
          return getError(localizeError("invalidEmail"), arguments);
        }
        return true;
      }
    };

```

## Example: phone validation rule
This example shows how to implement a phone number validation rule:
```javascript
    var getError = Forms.Validation.GetError, localizeError = Forms.Validation.LocalizeError;
    var S = Forms.Utils.String;

    Forms.Validation.Rules.phone = {
      fn: function (field, value) {
        if (!value) return true;
        if (!/^\s*\+?[0-9\s]+$/.test(value))
          return getError(localizeError("invalidPhone"), arguments);
        return true;
      }
    };
```