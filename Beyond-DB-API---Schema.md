# Schema
## description
### arguments
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| version | int | version of schema | required |
| fields | object | fields information | required |

### result
* Schema object

### methods
* None

## example
```javascript
var db = require('db');
var schema = db.schema;

var ItemSchema = new schema(1 /* version */, {
    itemname: { type: "string" },
    type: { type: "string" }
})

var CharacterSchema = new schema(1 /* version */, {
    name: { type: "string" },
    level: { type: "int" },
    type: { type: "string" }
})

var ProfileSchema = new schema(1 /* version */, {
    realname: { type: "string" },
    email: { type: "string", format: "email", optional: true }
})

var UserSchema = new schema(1 /* version */, {
    username: { type: "string" },
    password: "string",
    chips: { type: "int", min: 0, max: 999999 },
    profile: { type: "embedding", schema: ProfileSchema },
    items: { type: "array", elementType: { "type": "reference", schema: ItemSchema } },
    characters: { type: "array", elementType: { "type": "embedding", schema: CharacterSchema } }
});
```

## Specification
### Data Types
* null: can be used to represent both a null value and a nonexistent field: `{ "x" : null }`
* boolean: a boolean type, which can be used for the values true and false: `{ "x": true }`
* double: 64-bit floating point numbers: `{ "x": 3.14 }`
* int: 4-byte signed integers: `{ "x" : 3 }`
* long: 8-byte signed integers: `{ "x" : 3 }`
* string: Any string of UTF-8 characters: `{ "x": "foobar" }`
* date: Milliseconds since the epoch. The time zone is not stored: `{ "x" : new Date() }`
* array: Sets of lists of values: `{ "x": ["a", "b", "c"] }`
* embedding: embedding another schema.
* reference: object ID of other collection.