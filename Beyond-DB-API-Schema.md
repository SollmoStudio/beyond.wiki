# Using Schema
* Use `require('db').schema` object

# Constructor

### Arguments
| argument | type   | description        | optional |
|----------|--------|--------------------|----------|
| version  | Int    | version of schema  | required |
| fields   | Object | fields information | required |

### Result
* Schema object

### Example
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

# Methods
* None

# Data Types
* `null`: Can be used to represent both a null value and a nonexistent field: `{ "x" : null }`
* `boolean`: A boolean type, which can be used for the values true and false: `{ "x": true }`
* `double`: 64-bit floating point numbers: `{ "x": 3.14 }`
* `int`: 4-byte signed integers: `{ "x" : 3 }`
* `long`: 8-byte signed integers: `{ "x" : 3 }`
* `string`: Any string of UTF-8 characters: `{ "x": "foobar" }`
* `date`: Milliseconds since the epoch. The time zone is not stored: `{ "x" : new Date() }`
* `array`: Sets of lists of values: `{ "x": ["a", "b", "c"] }`
* `embedding`: Embedding another schema.
* `reference`: Object ID of other collection.