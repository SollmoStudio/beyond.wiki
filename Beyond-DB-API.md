# Usage

## Schema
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
```javascript
var db = require('db');
var userCollection = db.collection("db.user" /* collection name */,
    UserSchema /* schema */,
    { indexes: [ {username: 1, password: -1 } ], validations: [ firstValidateFunction. secondValidateFunction, lastValidateFunction ] } /* options */);
```

## Create
```javascript
val db = require('db');
var collection = db.collection(User);
collection.insert(new User({ username: "kseo", password : "mypass" }));
```

Or you can add multiple users at once:
```javascript
val db = require('db');
var collection = db.collection(User);
var user1 = new User({ username: "kseo", password : "mypass1" });
var user2 = new User({ username: "sgkim126", password : "mypass2" });
collection.insert([user1, user2]);
```

## Read
```javascript
var db = require('db');
var collection = db.collection(User);
collection.findOne({ username: "kseo" }).onSuccess(function (user) { ... }).onFailure(function (err) { ... });
```

An empty query document (i.e., {}) matches everything in the collection. If find isn't given a query document, it defaults to {}.

```javascript
var db = require('db');
var collection = db.collection(User);
collection.find().foreach(function (user) { ... })
```

You can query ranges with where, gt and lt:

```javascript
var db = require('db');
var collection = db.collection(User);
collection.find().where('chips').gt(1000).lt(2000).foreach(function (user) { ... })
```

## Update
```javascript
var db = require('db');
var collection = db.collection(User);
collection.findOne({ username: "kseo" }).onSuccess(function (user) { 
    user.password = "yourpass";
    collection.save(user);
});
```

You don't need to retrieve the document first if you want to update a property in the database directly:

```javascript
var db = require('db');
var collection = db.collection(User);
collection.update({ username: "kseo" }, { $set: { password: 'yourpass' }}).onSuccess(function (user) { ... });
```

## Delete
```javascript
var db = require('db');
var collection = db.collection(User);
collection.remove({ username: "kseo" }).onSuccess(function (user) { ... }).onFailure(function (err) { ... });
```

`collection.remove()` is a no-op in Beyond in contrary to other DB drivers which delete the entire collection. You must pass a query document as a parameter.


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

# References
* [Node.JS MongoDB Driver](http://mongodb.github.io/node-mongodb-native/)
* [Mongoose ODM](http://mongoosejs.com/docs/guide.html)
