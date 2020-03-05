## Table of content #
1. [Data](#data)
2. [Methods](#methods)
3. [Import](#import)

# Validation
## Data
### `Validations`
Object that contains results of every validation that were performed inside the component. It should be used only internally in mixin.
### Example
```javascript
validations: {
    banner_type: false,
    description_simpleText: false,
    logo_type: false,
    name_simpleText: true
}
```
## Methods
### `simpleTextValidation`
Checks if provided text is longer than 0 chars.
#### Arguments
1. `fieldName`
    * type: `string`
    * First part of a field name, that will be used in `validations` object. For consistency it should be same with the original field.
2. `text`
    * type: `string`
    * Text to validate.

***

### `fileTypeValidation`
Checks if provided file is `File` and if it is, checks for the file type. 
#### Arguments
*  `fieldName`
    * type: `string`
    * As above.
*  `file`
    * type: `File`
    * File to validate.
*  `type`
    * type: `string`
    * Type to check, ex. `'video'` or `'image'`. It can be more specific, for example `'video/mp4'`.

***

### `fullValidation`
Checks if all validations from `validations` object are positive.

## Import
It can be imported to component via `@mixins/validationMixin` path.