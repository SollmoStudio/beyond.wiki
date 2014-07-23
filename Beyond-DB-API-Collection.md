# arguments
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| collection | string | name for mongodb collection | required |
| schema | Schema | Schema to use this collection | required |
| option | object | indexes and validation functions | optional |

# result
* Collection object

# example
```javascript
var db = require('db');
var userCollection = db.collection("db.user" /* collection name */,
    UserSchema /* schema */,
    { indexes: [ {username: 1, password: -1 } ], validations: [ firstValidateFunction. secondValidateFunction, lastValidateFunction ] } /* options */);
```

# methods
## insert
### arguments
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| values | object | values for new document object | required |

### result
* Future object

### example
```javascript
userCollection.insert({ username: "kseo", password : "mypass" });
```
Or you can add multiple users at once:
```javascript
var user1 = { username: "kseo", password : "mypass1" };
var user2 = { username: "sgkim126", password : "mypass2" };
userCollection.insert(user1, user2);
```

## find
### arguments
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| query | Query| query | required |
| option | object | sort and select option | optional |

### result
* Future object

### example
```javascript
userCollection.find(someQuery, {sort: 'name', select: ['name', 'password']}).onSuccess(function (users) { ... })
```

## findOne
### arguments
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| query | Query| query | required |
| option | object | sort and select option | optional |

### result
* Future object

### example
```javascript
userCollection.findOne(someQuery, {sort: 'name', select: ['name', 'password']}).onSuccess(function (users) { ... })
```

## remove
### arguments
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| query | Query| query | required |
| option | object | sort option | optional |

### result
* Future object

### example
```javascript
userCollection.remove(someQuery).onSuccess(function (user) { ... }).onFailure(function (err) { ... });
```

`query.remove()` is a no-op in Beyond in contrary to other DB drivers which delete the entire collection. You must pass a query object as a parameter.

## removeOne
### arguments
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| query | Query| query | required |
| option | object | sort option | optional |

### result
* Future object

### example
```javascript
userCollection.removeOne(someQuery).onSuccess(function (user) { ... }).onFailure(function (err) { ... });
```

`query.removeOne()` is a no-op in Beyond in contrary to other DB drivers which delete the entire collection. You must pass a query object as a parameter.

## save
### arguments
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| document | Document | document to update | required |
### result
* Future object

### example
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