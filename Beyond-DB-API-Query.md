# Using Query
* Use `require('db').query` factory function

# Factory Function

### Arguments
* None

or

| argument | type   | description | optional |
|----------|--------|-------------|----------|
| field    | String | field name  | required |
| value    | *      | value       | required |
```require('db').query('field', value)```'ll same as the ```require('db').query().eq('field', value)```
### Result
* Query object

# Query Object Methods

## eq
### Arguments
| argument | type   | description | optional |
|----------|--------|-------------|----------|
| field    | String | field name  | required |
| value    | *      | value       | required |

### Result
* Query object

## neq
### Arguments
| argument | type   | description | optional |
|----------|--------|-------------|----------|
| field    | String | field name  | required |
| value    | *      | value       | required |

### Result
* Query object

## lt
### Arguments
| argument | type   | description | optional |
|----------|--------|-------------|----------|
| field    | String | field name  | required |
| value    | *      | value       | required |

### Result
* Query object

## gt
### Arguments
| argument | type   | description | optional |
|----------|--------|-------------|----------|
| field    | String | field name  | required |
| value    | *      | value       | required |

### Result
* Query object

### lte
### Arguments
| argument | type   | description | optional |
|----------|--------|-------------|----------|
| field    | String | field name  | required |
| value    | *      | value       | required |

## gte
### Arguments
| argument | type   | description | optional |
|----------|--------|-------------|----------|
| field    | String | field name  | required |
| value    | *      | value       | required |

### Result
* Query object

## where
### Arguments
| argument | type     | description | optional |
|----------|----------|-------------|----------|
| callback | Function | [callback function for where clause](http://docs.mongodb.org/manual/reference/operator/query/where/) | required |
| value    | *        | value       | required |

### Result
* Query object

## in
### Arguments
| argument | type   | description | optional |
|----------|--------|-------------|----------|
| field    | String | field name  | required |
| values   | array  | values      | required |

## nin
### Arguments
| argument | type   | description | optional |
|----------|--------|-------------|----------|
| field    | String | field name  | required |
| values   | array  | values      | required |


## or
### Arguments
| argument | type  | description | optional           |
|----------|-------|-------------|--------------------|
| query1   | Query |             | required           |
| queryN   | Query |             | variable arguments |

### Result
* Query object

## and
### Arguments
| argument | type  | description | optional           |
|----------|-------|-------------|--------------------|
| query1   | Query |             | required           |
| queryN   | Query |             | variable arguments |

### Result
* Query object

# Example
```javascript
var query = require('db').query;
var q1 = query().eq('name', 'kseo').eq('password', request.password).lt('created', yesterday);
var q2 = query().eq('name', 'sgkim126').eq('password', request.password).lt('created', yesterday);
var someQuery = q1.or(q2);

var q3 = query().eq('name', 'kseo');
var q4 = query().eq('name', 'sgkim126');
var q5 = q3.or(q4);
var equalToSomeQuery = q5.eq('password', request.password).lt('created', yesterday);

var equalToOtherQueries = query().where(function(user) {
    return (user.name === 'kseo' || user.name === 'sgkim126') && user.password === request.password && user.created < yesterday;
});
```