# Using Collection
* Use `require('db').Collection` object

# Constructor
### Arguments
| argument   | type   | description                      | optional |
|------------|--------|----------------------------------|----------|
| collection | String | name for mongodb collection      | required |
| schema     | Schema | Schema to use this collection    | required |
| option     | Object | indexes and validation functions | optional |

### Result
* Collection object

### Example
```javascript
var db = require('db');
var userCollection = db.collection("db.user" /* collection name */,
    UserSchema /* schema */,
    { indexes: [ {username: 1, password: -1 } ],
      validations: [ firstValidateFunction, secondValidateFunction, lastValidateFunction ] } /* options */);
```

# Methods
## insert
### Arguments
| argument | type   | description                    | optional |
|----------|--------|--------------------------------|----------|
| values   | Object | values for new document object | required |

### Result
* Future object

### Example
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
### Arguments
| argument | type   | description            | optional |
|----------|--------|------------------------|----------|
| query    | Query  | query                  | required |
| option   | Object | sort and select option | optional |

#### option
* limit
 * The maximum number of documents
* skip
 * The number of documents to skip
* orderBy

### Result
* Future object

### Example
```javascript
var db = require('db');
userCollection
  .find(someQuery, {orderBy: { 'name': db.ASC, 'anotherName': db.DESC }, limit: 3})
  .onSuccess(function (users) { ... });
```

## findOne
### Arguments
| argument | type   | description            | optional |
|----------|--------|------------------------|----------|
| query    | Query  | query                  | required |

### Result
* Future object

### Example
```javascript
userCollection.findOne(someQuery).onSuccess(function (user) { ... });
```

## findOneAndRemove
### Arguments
| argument | type   | description            | optional |
|----------|--------|------------------------|----------|
| query    | Query  | query                  | required |

### Result
* Future object

### Example
```javascript
userCollection.findOneAndRemove(someQuery).onSuccess(function (user) { ... });
```

## count
### Arguments
| argument | type   | description            | optional |
|----------|--------|------------------------|----------|
| query    | Query  | query                  | required |

### Result
* Future object

### Example
```javascript
userCollection.count(someQuery).onSuccess(function (userCount) { ... });
```

## remove
### Arguments
| argument | type   | description | optional |
|----------|--------|-------------|----------|
| query    | Query  | query       | required |

### Result
* Future object

### Example
```javascript
userCollection.remove(someQuery).onSuccess(function (lastError) { ... }).onFailure(function (err) { ... });
```

`query.remove()` is a no-op in Beyond in contrary to other DB drivers which delete the entire collection. You must pass a query object as a parameter.

## removeOne
### Arguments
| argument | type   | description | optional |
|----------|--------|-------------|----------|
| query    | Query  | query       | required |

or

| argument | type     | description            | optional |
|----------|----------|------------------------|----------|
| document | Document | the document to remove | required |

### Result
* Future object

### Example
```javascript
userCollection.removeOne(someQuery).onSuccess(function (lastError) { ... }).onFailure(function (err) { ... });

userCollection.find(someQuery).onSuccess(function (users) {
  users.map(function(user) {
    if (checkSomethingWith(user)) {
      userCollection.remove(user);
    }
  });
}).onFailure(function (err) { ... });
```

`query.removeOne()` is a no-op in Beyond in contrary to other DB drivers which delete the entire collection. You must pass a query object as a parameter.

## save
### Arguments
| argument | type     | description        | optional |
|----------|----------|--------------------|----------|
| document | Document | document to update | required |

### Result
* Future object

### Example
```javascript
userCollection.findOne(someQuery).onSuccess(function (user) { 
    user.password("yourpass");
    userCollection.save(user);
});
```

## drop
### Arguments
| argument | type     | description | optional |
|----------|----------|-------------|----------|
|          |          |             |          |

### Result
* Future boolean

### Example
```javascript
userCollection.insert(document).onSuccess(function (document) { 
    userCollection.drop();
});
```

# Etc
Below feature is on discussion.  
~~You don't need to retrieve the document first if you want to update a property in the database directly:~~

```javascript
userCollection.update({ username: "kseo" }, { $set: { password: 'yourpass' }}).onSuccess(function (user) { ... });
```