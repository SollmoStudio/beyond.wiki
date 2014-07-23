# Usage

## Schema
### arguments
1. schema version
1. fields information as object

### result
1. Schema object

### example
```javascript
var db = require('db');
var Schema = db.Schema;

var ItemSchema = new Schema(1 /* version */, {
    itemname: { type: "string" },
    type: { type: "string" }
})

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
    items: { type: "array", elementType: { "type": "reference", schema: ItemSchema } },
    characters: { type: "array", elementType: { "type": "embedding", schema: CharacterSchema } }
});
```

## Collection
### arguments
1. collection name
1. Schema object
1. options

### result
1. Collection object

### example
```javascript
var db = require('db');
var userCollection = db.collection("db.user" /* collection name */,
    UserSchema /* schema */,
    { indexes: [ {username: 1, password: -1 } ], validations: [ firstValidateFunction. secondValidateFunction, lastValidateFunction ] } /* options */);
```

### Create
```javascript
userCollection.insert(userCollection.new({ username: "kseo", password : "mypass" }));
```

Or you can add multiple users at once:
```javascript
var user1 = userCollection.new({ username: "kseo", password : "mypass1" });
var user2 = userCollection.new({ username: "sgkim126", password : "mypass2" });
userCollection.insert(user1, user2);
```

## Query
```javascript
var getOneQuery = userCollection.findOne();
var getManyQuery = userCollection.find();
```

### Read
```javascript
userCollection.findOne().where({ username: "kseo" }).read().onSuccess(function (user) { ... }).onFailure(function (err) { ... });
```

An empty query document (i.e., {}) matches everything in the collection. If find isn't given a query document, it defaults to {}.

```javascript
userCollection.find().read().onSuccess(function (users) { ... })
```

You can query ranges with where, gt and lt:

```javascript
userCollection.find().where('chips').gt(1000).lt(2000).read().onSuccess(function (users) { ... })
```

### Update
```javascript
userCollection.findOne({ username: "kseo" }).read().onSuccess(function (user) { 
    user.password = "yourpass";
    userCollection.save(user);
});
```

Below feature is on discussion.
~~You don't need to retrieve the document first if you want to update a property in the database directly:~~

```javascript
userCollection.update({ username: "kseo" }, { $set: { password: 'yourpass' }}).onSuccess(function (user) { ... });
```

### Delete
```javascript
userCollection.find().where({ username: "kseo" }).remove().onSuccess(function (user) { ... }).onFailure(function (err) { ... });
```

`query.remove()` is a no-op in Beyond in contrary to other DB drivers which delete the entire collection. You must pass a query document as a parameter.


# Migration
```javascript
var User = new Schema({ 
    schemaVersion: 3,
    records: {
        username: "string",
        password: "string",
        chips: "int", // added in schemaVersion 2
        gold: "int", // added in schemaVersion 3
    },
    indices: [ "username" ],
    migrate: function (schemaVersion, user) {
        switch (schemaVersion) {
        case 1:
            user.chips = 0;
            // fall through
        case 2:
            user.gold = 0;
            break;
        }
    }
});
```

# Specification

## Schema

### Data Types
* null: can be used to represent both a null value and a nonexistent field: `{ "x" : null }`
* boolean: a boolean type, which can be used for the values true and false: `{ "x": true }`
* double: 64-bit floating point numbers: `{ "x": 3.14 }`
* int: 4-byte signed integers: `{ "x" : 3 }`
* long: 8-byte signed integers: `{ "x" : 3 }`
* string: Any string of UTF-8 characters: `{ "x": "foobar" }`
* date: Milliseconds since the epoch. The time zone is not stored: `{ "x" : new Date() }`
* array: Sets of lists of values: `{ "x": ["a", "b", "c"] }`

# Optional Requirements
* Automatic Validation
* Complex data types (embedded documents)

# Further Work
* Binary data type
* Update with query

# References
* [Node.JS MongoDB Driver](http://mongodb.github.io/node-mongodb-native/)
* [Mongoose ODM](http://mongoosejs.com/docs/guide.html)
