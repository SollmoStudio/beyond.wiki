# Using ObjectId
* Use `require('db').ObjectId` method.

# Constructor
### Arguments
| argument  | type   | description    | optional |
|-----------|--------|----------------|----------|
| object id | String | object id      | optional |

### Result
* ObjectId object.
### Example
```javascript
var db = require('db');
var generatedObjectId = db.ObjectId()
var specificObjectId = db.ObjectId("54073619521b5fd89c9cc68a")
```

# Getter
| name      | type   | description      |
|-----------|--------|------------------|
| stringify | String | object id value. |