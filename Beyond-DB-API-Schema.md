# Using Schema
* Use `require('db').Schema` object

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
var Schema = db.Schema;
var Collection = db.Collection;

var ItemSchema = new Schema(1 /* version */, {
    itemname: { type: "string" },
    type: { type: "string" }
})

var ItemCollection = new Collection("game.item", ItemSchema);

var CharacterSchema = new Schema(1 /* version */, {
    name: { type: "string" },
    level: { type: "int" },
    type: { type: "string" }
})

var ProfileSchema = new Schema(1 /* version */, {
    realname: { type: "string" },
    email: { type: "string", format: "email", optional: true }
})

var UserSchema = new Schema(1 /* version */, {
    username: { type: "string" },
    password: "string",
    chips: { type: "int", min: 0, max: 999999 },
    profile: { type: "embedding", schema: ProfileSchema },
    items: { type: "array", elementType: { "type": "reference", collection: ItemCollection } },
    characters: { type: "array", elementType: { "type": "embedding", schema: CharacterSchema } }
});
```

# Methods
* None

# Data Types
* `boolean`: A boolean type, which can be used for the values true and false: `{ "x": true }`
* `double`: 64-bit floating point numbers: `{ "x": 3.14 }`
* `int`: 4-byte signed integers: `{ "x" : 3 }`
* `long`: 8-byte signed integers: `{ "x" : 3 }`
* `string`: Any string of UTF-8 characters: `{ "x": "foobar" }`
* `date`: Milliseconds since the epoch. The time zone is not stored: `{ "x" : new Date() }`
* `array`: Sets of lists of values: `{ "x": ["a", "b", "c"] }`
* `embedding`: Embedding another schema.
* `reference`: Object ID of other collection.

# Options
* `nullable`
* `default`
 * Set the default value.
* `min`, `max`
 * The minimum and maximum value for numerics
 * For `double`, `int` and `long` types.
* `collection`
 * The collection name the this field is referencing.
 * Only for `reference` type.
* `embedding`
 * The schema of the document.
 * Only for `embedding` type.
* `elementType`
 * Type of the array element.
 * Only for `array` type.