The DataEntry widget requires an utility to implement client side localization, which, for example, is used to display localized error messages.

These two libraries are supported:
* [I.js](https://github.com/RobertoPrevato/I.js)
* [i18n-js](https://github.com/fnando/i18n-js)

The first should be used only if advanced features like parsing of dates, support for currencies, etc., **are not needed** in other parts of the application. The second should be used if advanced localization features are required in other parts of the application.

The DataEntry widget itself only requires support for **scoped translations** (see examples below).

## Example with I.js
This example shows how to implement localization using [I.js](https://github.com/RobertoPrevato/I.js).
First, load the i.js library, in the desired way, for example:
```html
  <script src="scripts/libs/i.js"></script>
```
Then, make sure that its **regional** object is extended with the required texts and cultures:
_(Example using Lodash: _ global variable)_
```js
_.extend(I.regional, {
  
  "en": {
    "errors": {
      "emptyValue": "The field cannot be empty",
      "selectValue": "Please select a value",
      "notInteger": "The value is not a valid integer",
      "minValue": "The minimum value is {{min}}",
      "maxValue": "The maximum value is {{max}}",
      "invalidValue": "The value is invalid",
      "canContainOnlyLetters": "The field can contain only letters",
      "canContainOnlyDigits": "The field can contain only digits",
      "mustBeChecked": "This must be checked"
    }
  }
});
```

## Example with i18n-js
This example shows how to implement localization using [i18n-js](https://github.com/fnando/i18n-js).
First, load the i18n-js library, in the desired way, for example:
```html
  <script src="scripts/libs/i18n.js"></script>
  <script>
    I18n.defaultLocale = "en";
    I18n.locale = "en";
  </script>
```

Then, make sure that its **translations** object is extended with the required texts and cultures:
_(Example using Lodash: _ global variable)_
```js
_.extend(I18n.translations, {
  
  "en": {
    "errors": {
      "emptyValue": "The field cannot be empty",
      "selectValue": "Please select a value",
      "notInteger": "The value is not a valid integer",
      "minValue": "The minimum value is {{min}}",
      "maxValue": "The maximum value is {{max}}",
      "invalidValue": "The value is invalid",
      "canContainOnlyLetters": "The field can contain only letters",
      "canContainOnlyDigits": "The field can contain only digits",
      "mustBeChecked": "This must be checked"
    }
  }
});
```
