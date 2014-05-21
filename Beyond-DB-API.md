# Usage

## Schema
```javascript
var userSchema = { 
    schemaVersion: 1,
    records: {
        username: "string",
        password: "string"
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
