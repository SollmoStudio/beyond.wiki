* isSuccess
 * Boolean
* isCompleted
 * Boolean
* result
 * Object

## Create
* take nullary function returns Object

### Example
```javascript
val future = new Future(function() {
/* ... */
return something
});
```

## onComplete
* take binary function without returns

### Example
```javascript
future.onComplete(function(result, isSuccess) {
    if (isSuccess) {
        /* ... */
    } else {
        /* ... */
    }
});
```

## onSuccess
* take unary function without returns

### Example
```javascript
future.onSuccess(function(result) {
    /* ... */
});
```

## onFailure
* take unary function without returns

### Example
```javascript
future.onFailure(function(result) {
    /* ... */
});
```

## map
* take function (T -> U)
* return a future of U.

### Example
```javascript
future.map(function(result) {
    return doSometingWith(result)
});
```

## flatMap
* take function (T -> Future(U))
* return a future of U.

### Example
```javascript
future.flatMap(function(result) {
    return doSometingWith(result)
});
```