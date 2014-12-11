# Using HTTP Client Module

* Use `require` to load the module

```javascript
var request = require('http-client');
```

# Static Methods

## get/head/post/put/delete/option/patch

Create a new request.

### Arguments
| argument  | type   | description | optional |
|-----------|--------|-------------|----------|
| url       | String | request URL | required |

### Result
* HttpClient object

### Example
```javascript
var request = require('http-client');
var future = request.post('http://somenet.com/post').end();
```

# Class Methods

## set

Set headers and return a new HttpClient object.

### Arguments
| argument  | type   | description    | optional |
|-----------|--------|----------------|----------|
| headers   | Object | Headers to set | required |

### Result
* HttpClient object

### Example
```javascript

var request = require('http-client');
var future = request.post('http://somenet.com/post')
  .set({'some-header-key': 'some-header-value'})
  .end();
```

## set

Set headers and return a new HttpClient object.

### Arguments
| argument  | type   | description    | optional |
|-----------|--------|----------------|----------|
| headers   | Object | Headers to set | required |

### Result
* HttpClient object

### Example
```javascript

var request = require('http-client');
var future = request.post('http://somenet.com/post')
  .set({'some-header-key': 'some-header-value'})
  .end();
```