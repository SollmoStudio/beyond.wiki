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
* take unary function without returns

### Example
```javascript
future.onComplete(function(result) {
    if (result.isSuccess) {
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