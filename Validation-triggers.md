DataEntry has built-in support for validation triggers between fields. This is useful in many cases: for example when validating fields that affect each other (and the validation rules of each other, depending on their vale). A trigger is defined in a schema, using an array of property names.

An example is the validation of a new password and password confirmation field:
```html
<form method="post" action="?" action="?" autocomplete="off">
  <fieldset>
    <label>New password</label>
    <input type="password" name="new-password" /><br />
    <label>Password confirmation</label>
    <input type="password" name="password-confirmation" /><br />
  </fieldset>
</form>
```

```js
const dataentry = new DataEntry({
  schema: {
    "new-password": {
      validation: function() {
        var confirmation = this.getFieldValue("password-confirmation");
        return confirmation ? ["required", { 
           name: "equal", 
           params: confirmation, 
           message: "The passwords don't match"
        }] : ["required"];
      },
      trigger: ["password-confirmation"]
    },
    "password-confirmation": {
      validation: ["required"],
      trigger: ["new-password"]
    }
  }, // {...}
```

Note that two fields may trigger each other's validation, DataEntry handle triggers to not cause stack overflow. The example above has exactly this case.

Examples in a live demo:
* [Conditional rules](https://robertoprevato.github.io/demos/dataentry/index.html#/conditional-rules).

### Examples
In the example below, field `a` triggers the validation of field `b`, after its validation. `b` and `c` trigger validation of `a`.
```js
    const a = new DataEntry({
      schema: {
        a: {
          validation: function () {
            return ["none"];
          },
          trigger: ["b"]
        },
        b: {
          validation: function () {
            return ["none"];
          },
          trigger: ["a"]
        },
        c: {
          validation: function () {
            return ["none"];
          },
          trigger: ["a"]
        }
      },
      // {...}
    })
```

In the example below, field `a` triggers the validation of fields `b` and `c`.
```js
    const a = new DataEntry({
      schema: {
        a: {
          validation: function () {
            return ["none"];
          },
          trigger: ["b", "c"]
        },
        b: {
          validation: function () {
            return ["none"];
          }
        },
        c: {
          validation: function () {
            return ["none"];
          }
        }
      },
      // {...}
    })
```
