# arguments
* None

# result
* Query object

# methods
## eq
### arguments
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| field | string | field name | required |
| value | * | value | required |
### result
* Query object

## neq
### arguments
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| field | string | field name | required |
| value | * | value | required |
### result
* Query object

## lt
### arguments
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| field | string | field name | required |
| value | * | value | required |

## gt
### arguments
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| field | string | field name | required |
| value | * | value | required |
### result
* Query object

### lte
### arguments
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| field | string | field name | required |
| value | * | value | required |

## gte
### arguments
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| field | string | field name | required |
| value | * | value | required |
### result
* Query object

## where
### arguments
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| callback | function | [callback function for where clause](http://docs.mongodb.org/manual/reference/operator/query/where/) | required |
| value | * | value | required |
### result
* Query object

## or
### arguments
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| query1 | Query |  | required |
| queryN | Query |  | variable arguments |
### result
* Query object

## and
### arguments
| argument | type | description | optional |
|----------|:----:|:------------|:--------:|
| query1 | Query |  | required |
| queryN | Query |  | variable arguments |
### result
* Query object

# example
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