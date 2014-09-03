# Usage
* [Schema](https://github.com/SollmoStudio/beyond/wiki/Beyond-DB-API-Schema)
* [Query](https://github.com/SollmoStudio/beyond/wiki/Beyond-DB-API-Query)
* [Collection](https://github.com/SollmoStudio/beyond/wiki/Beyond-DB-API-Collection)
* [ObjectId](https://github.com/SollmoStudio/beyond/wiki/Beyond-DB-API-ObjectId)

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

# Further Work
* Binary data type
* Update with query

# References
* [Node.JS MongoDB Driver](http://mongodb.github.io/node-mongodb-native/)
* [Mongoose ODM](http://mongoosejs.com/docs/guide.html)