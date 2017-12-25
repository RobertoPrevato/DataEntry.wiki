One of the main objectives of the DataEntry library is to allow the implementation of validation and formatting strategies that are consistent across whole applications.
To achieve this objective, the DataEntry library is designed to:
* separate the validation functions from the parts of code that are using them
* allow the definition of validation and formatting schemas in a declarative way
* unify the code that decorates the fields, marking them in valid, invalid or neutral state

This is both to avoid code repetition and to avoid tedious operations like implementing the fields decoration in every single view, which doesn't scale well when many people work on different parts of an application.

## Validation
The DataEntry library is designed to:
* keep the concrete validation functions in a global variable: `Forms.Validation.Rule`
* require each instance of `Forms.DataEntry` to have a schema that defines validation rules by property

### Example: implementation of validation rules
This example shows how validation can be implemented using the DataEntry widget.

Imagine to have an html view like this:
```html
    <form id="example-form" method="post" action="?" action="?" autocomplete="off">
      <fieldset>
        <legend>Example</legend>
        <label for="fn">First name</label>
        <input id="fn" type="text" name="first-name" /><br />

        <label for="ln">Last name</label>
        <input id="ln" type="text" name="last-name" /><br />
      </fieldset>
      <fieldset>
        <legend>Contacts</legend>
        <dl>
          <dt>
            <label for="ef">Email:</label>
          </dt>
          <dd>
            <input id="ef" type="text" name="email" />
          </dd>
          <dt>
            <label for="pf">Phone:</label>
          </dt>
          <dd>
            <input id="pf" type="text" name="phone" />
          </dd>
        </dl>
      </fieldset>

      <fieldset class="buttons">
        <button class="submit btn">Save</button>
      </fieldset>
    </form>
```

First, validation rules must be implemented for the `email` and `phone` fields, extending the `Forms.Validation.Rules` object, since these specific rules are not included in the library:
```javascript
    var getError = Forms.Validation.GetError, localizeError = Forms.Validation.LocalizeError;
    var S = Forms.Utils.String;
    //add email validation rule:
    Forms.Validation.Rules.email = {
      fn: function (field, value) {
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

    Forms.Validation.Rules.phone = {
      fn: function (field, value) {
        if (!value) return true;
        if (!/^\s*\+?[0-9\s]+$/.test(value))
          return getError(localizeError("invalidPhone"), arguments);
        return true;
      }
    };
```
Once validation rules are defined inside the `Forms.Validation.Rules` object, they can be reused in any form, by declaring an instance of `Forms.DataEntry` object that includes them it in its schema:

```javascript
    //declare a dataentry for the above form
    var dataentry = new Forms.DataEntry({
      element: document.getElementById("example-form"),
      schema: {
        "first-name": {
          validation: ["required"],//NB: the 'required' validation rule is included in dataentry.js
          format: ["cleanSpaces"]  //trims and removes multiple spaces from values
        },
        "last-name": {
          validation: ["required"],//NB: the 'required' validation rule is included in dataentry.js
          format: ["cleanSpaces"]  //trims and removes multiple spaces from values
        },
        "email": {
          validation: ["required", "email"]
        },
        "phone": {
          validation: ["required", "phone"]
        }
      }
    });
```
The validation schema is matched to input by their `name` property. This is intentional because it follows the standard HTML: [many input fields can have the same name](http://ugrose.com/content/demos/dataentry/multiple-fields.html) (representing the same kind of data).
The instance of DataEntry takes care of registering event handlers to fields, to handle validation, formatting and constraints, and displaying of error messages.

The instance of dataentry offers a `validate` function, that returns an ES6 Promise object describing the result of the validation process:
```javascript
   dataentry.validate().then(function (data) {
     if (data.valid) {
       //the validation succeeded
       console.log(data.values);
     } else {
       //the validation failed (the dataentry already took care of displaying error messages)
       console.log(data.errors);
     }
   }, function () {
     //an exception happened while applying validation logic, TODO: handle this situation
   });
```

### Disposing of a DataEntry
Once a dataentry is not useful anymore (for example, when replacing a view with another HTML view), it should be disposed:
```javascript
   dataentry.dispose();
```

Disposing a dataentry removes its reference to a DOM element; removes all event handlers that were attached to the element and other objects used internally for validating and formatting.