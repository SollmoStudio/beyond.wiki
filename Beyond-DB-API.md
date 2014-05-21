# Usage

## Schema
```javascript
var userSchema = { 
    schemaVersion: 1,
    records: {
        username: "string",
        password: "string"
    },
    defaults: {
        password: "mypass"
    },
    keys: [ "username" ]
};
```

## Create
```javascript
val db = require('db');
var collection = db.collection(userSchema);
collection.insert({ username: "kseo", password : "mypass" });
```

Or you can add multiple users at once:
```javascript
val db = require('db');
var collection = db.collection(userSchema);
var user1 = { username: "kseo", password : "mypass1" };
var user2 = { username: "sgkim126", password : "mypass2" };
collection.insert([user1, user2]);
```

## Read
```javascript
var db = require('db');
var collection = db.collection(userSchema);
collection.findOne({ username: "kseo" }).onSuccess(function (user) { ... }).onFailure(function (err) { ... });
```

## Update
```javascript
var db = require('db');
var collection = db.collection(userSchema);
collection.findOne({ username: "kseo" }).onSuccess(function (user) { 
    user.password = "yourpass";
    collection.save(user);
});
```

## Delete
```javascript
var db = require('db');
var collection = db.collection(userSchema);
collection.remove({ username: "kseo" }).onSuccess(function (user) { ... }).onFailure(function (err) { ... });
```

`collection.remove()` is a no-op in Beyond in contrary to other DB drivers which delete the entire collection. You must pass a query document as a parameter.


# Migration
```javascript
var userSchema = { 
    schemaVersion: 3,
    records: {
        username: "string",
        password: "string",
        chips: "int", // added in schemaVersion 2
        gold: "int", // added in schemaVersion 3
    },
    keys: [ "username" ],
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
};
```
