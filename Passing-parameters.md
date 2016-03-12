Every validation and formatting rule can receive custom parameters, defined in the dataentry schema. To do so, define the validation or formatting rules using objects, instead of strings.
This example shows how to configure a validation rule to receive a custom parameter, and without:

```javascript
    var dataentry = new Forms.DataEntry({
      element: document.getElementById("test-form"),
      schema: {
        name: {
          validation: [{ name: "required", params: { foo: 222 } }],// the `required` validation function is called with the given option
          format: ["cleanSpaces"]
        },
        "favored-food": {
          validation: ["required"]// the `required` validation function is called without parameters
        },
```