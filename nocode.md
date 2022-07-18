# Nocode engine speficition

## Data type
> This doesn't make new wheel. My philosophi is based on javascript (also typescript) we defined new definition language (you can understand this as configuration)
### Primitive type
  - Boolean
  - String
  - Number
  - Array([Number], [Boolean], [String])
  - Any
  - Object
### Basic type
> One of them just are data type that override primitive type but add a little validation rules (e.g. Data type `Text` actually is a `String` but it can only be up to 255 length)
  - Text
  - Longtext
  - Date
  - Datetime
  - Email
  - Url
  - File

### User definition type (inspired from Object-oriented programming)
> User can defined their own data type base on these data types above
```
{
  "name": "Dog",
  "extends": "Animal",
  "definition": {
    "legs": "Number",
    "meta": {
      "a": "Number",
      "b": "[Number]",
      "c": "Any",
    },
    "thing": "Thing",
    "theOtherThings": "[Thing]",
    ...
  }
}
```
 
   