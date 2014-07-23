# Usage

## Schema
### arguments
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| version | int | version of schema | required |
| fields | object | fields information | required |

### result
* Schema object

### example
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

## Query
### arguments
* None

### result
* Query object

### methods
#### eq
##### arguments
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| field | string | field name | required |
| value | * | value | required |

#### neq
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| field | string | field name | required |
| value | * | value | required |

#### lt
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| field | string | field name | required |
| value | * | value | required |

#### gt
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| field | string | field name | required |
| value | * | value | required |

#### lte
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| field | string | field name | required |
| value | * | value | required |
#### gte
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| field | string | field name | required |
| value | * | value | required |

#### where
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| callback | function | [callback function for where clause](http://docs.mongodb.org/manual/reference/operator/query/where/) | required |
| value | * | value | required |

#### or
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| query1 | Query |  | required |
| queryN | Query |  | variable arguments |

#### and
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| query1 | Query |  | required |
| queryN | Query |  | variable arguments |

### example
```javascript
var query = require('db').query;
var q1 = query().eq('name', 'kseo').eq('password', request.password).lt('created', yesterday);
var q2 = query().eq('name', 'sgkim126').eq('password', request.password).lt('created', yesterday);
var someQuery = q1.or(q2);

var q3 = query().eq('name', 'kseo');
var q4 = query().eq('name', 'sgkim126');
var q5 = q3.or(q4);
var equalToSomeQuery = q5.eq('password', request.password).lt('created', yesterday);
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