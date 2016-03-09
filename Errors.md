This page describes all exception raised by the DataEntry library. The reasons for managing raised exceptions as error codes with links to the GitHub wiki, rather than human readable messages, being:
1. keep the minified code as light as possible
2. enforce longer descriptions written comfortably in the GitHub wiki, rather than trying to guess which combination in the code is best to communicate the root cause of an error

## 1
Missing implementation of Promise.

## 2
Missing implementation of i18n.

## 3
Missing validation rule definition. A dataentry schema has been configured to use a validation rule, which is not defined inside the Forms.Validation.Rules variable.
**How to resolve:**
Either define the validation rule inside the Forms.Validation.Rules object, or correct the dataentry schema.

