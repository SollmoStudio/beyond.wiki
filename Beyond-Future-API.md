## Create
### Example
```javascript
val future = new Future(function() {
/* ... */
return something
});
```
## onComplete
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
### Example
```javascript
future.onSuccess(function(result) {
    /* ... */
});
```
## onFailure
### Example
```javascript
future.onFailure(function(result) {
    /* ... */
});
```