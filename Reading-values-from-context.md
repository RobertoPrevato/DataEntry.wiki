Zealous programmers may argue that reading values from the input fields is not as rigorous as reading values from the business object (for example: the `scope` in Angular 1.x, the `model` in Knockout).
This is why the DataEntry library offers two different ways to read values from the input fields:
* a `DomHarvester`, which reads values from the HTML elements
* a `ContextHarvester`, which reads values from a context

By default, the DataEntry library utilizes the DomHarvester, but it's possible to configure it to read values from a context, this way:
```javascript
Forms.DataEntry.prototype.harvesterType = Forms.Harvesting.ContextHarvester;
```
When using the ContextHarvester object, every dataentry schema must specify the function that returns the object from which values should be read, by the name of `dataentryObjectGetter`.

For example, with Knockout:
```javascript
      //the validation schema is defined inside the view model
      schema: {
        name: {
          validation: ["required"],
          format: ["cleanSpaces"]
        },
        age: {
          validation: ["required", "integer"]
        },
        band: {
          validation: ["required"],
          format: ["cleanSpaces"]
        }
      },

      //Example: if it desired to read the values from the model, uncomment the following 3 lines
      dataentryObjectGetter: function () {
        return this.personEdit;
      }
    });
```
The ContextHarvester reads the values for each property that requires validation or formatting (e.g. each property described in the schema) by matching the names of the properties. It automatically unwrap the values that are functions, to support libraries using the `observable pattern`, like Knockout.
As a side note, the [Knockout example](http://ugrose.com/content/demos/dataentry/knockout.html) includes this logic.

That said, the DataEntry still manipulates the fields for formatting purpose (if formatting is enabled and used), and when changing their values triggers a `change` event on the fields, so that libraries like Angular and Knockout can update the model as a consequence. If formatting is undesired for this reason, it can be disabled globally by:
* disabling implicit format (code below)
* not defining any format in the dataentry schemas

```javascript
DataEntry.prototype.defaults.allowImplicitFormat = false;
```

## Specify a value getter for a specific property
Another option is to specify a value getter function for a specific property in the dataentry schema, for example:
```javascript
      schema: {
        name: {
          validation: ["required"],
          format: ["cleanSpaces"],
          valueGetter: function () {
            //this function is called in the context specified for the dataentry
            //for example, the model in Knockout or the scope in Angular 1.x
            return this.person.name;
          }
        },
```