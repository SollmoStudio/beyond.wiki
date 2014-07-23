# Usage
* [Schema](https://github.com/SollmoStudio/beyond/wiki/Beyond-DB-API-Schema)
* [Query](https://github.com/SollmoStudio/beyond/wiki/Beyond-DB-API-Query)

## Collection
### arguments
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| collection | string | name for mongodb collection | required |
| schema | Schema | Schema to use this collection | required |
| option | object | indexes and validation functions | optional |

### result
* Collection object

#### example
```javascript
var db = require('db');
var userCollection = db.collection("db.user" /* collection name */,
    UserSchema /* schema */,
    { indexes: [ {username: 1, password: -1 } ], validations: [ firstValidateFunction. secondValidateFunction, lastValidateFunction ] } /* options */);
```

### methods
#### new
##### arguments
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| values | object | values for new document object | required |

##### result
* Document object

#### find
##### arguments
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| query | Query| query | required |
| option | object | sort and select option | optional |

##### result
* Future object

#### findOne
##### arguments
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| query | Query| query | required |
| option | object | sort and select option | optional |

##### result
1. Future object

#### remove
##### arguments
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| query | Query| query | required |
| option | object | sort option | optional |

##### result
* Future object

#### removeOne
##### arguments
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| query | Query| query | required |
| option | object | sort option | optional |

##### result
* Future object

### example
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



### Read
```javascript
userCollection.findOne(someQuery, {sort: 'name'}).onSuccess(function (user) { ... }).onFailure(function (err) { ... });
userCollection.find(someQuery, {sort: 'name', select: ['name', 'password']}).onSuccess(function (users) { ... })
```

### Update
```javascript
userCollection.findOne(someQuery).onSuccess(function (user) { 
    user.password("yourpass");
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
userCollection.remove(someQuery).onSuccess(function (user) { ... }).onFailure(function (err) { ... });
userCollection.removeOne(someQuery).onSuccess(function (user) { ... }).onFailure(function (err) { ... });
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

# Further Work
* Binary data type
* Update with query

# References
* [Node.JS MongoDB Driver](http://mongodb.github.io/node-mongodb-native/)
* [Mongoose ODM](http://mongoosejs.com/docs/guide.html)