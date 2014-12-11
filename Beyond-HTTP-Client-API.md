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

# Instant Methods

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

## query

Set querystring and return a new HttpClient object.

### Arguments
| argument  | type   | description          | optional |
|-----------|--------|----------------------|----------|
| queries   | Object | Query strings to set | required |

### Result
* HttpClient object

### Example
```javascript
var request = require('http-client');
var future1 = request.get('http://somenet.com/get?hello=world')
  .end();
// ==
var future2 = request.get('http://somenet.com/get')
  .query({'hello': 'world'})
  .end();
```

## send

Set form body and return a new HttpClient object.

### Arguments
| argument  | type   | description      | optional |
|-----------|--------|------------------|----------|
| form data | Object | Form data to set | required |

### Result
* HttpClient object

### Example
```javascript
var request = require('http-client');
var future = request.post('http://somenet.com/post')
  .send({'id': 'beyond', 'password'})
  .end();
```

## json

Set JSON body and return a new HttpClient object.

### Arguments
| argument  | type   | description      | optional |
|-----------|--------|------------------|----------|
| JSON body | Object | JSON body to set | required |

### Result
* HttpClient object

### Example
```javascript
var request = require('http-client');
var future = request.post('http://somenet.com/post')
  .json({'key': 'value', 'another': 'another-value'})
  .end();
```

## auth

Set authentication and return a new HttpClient object.

### Arguments
| argument    | type   | description       | optional |
|-------------|--------|-------------------|----------|
| username    | String | Username for auth | required |
| password    | String | Password for auth | required |
| auth scheme | String | Auth scheme       | optional |

### Options
* If `auth scheme` is not specified, `basic` will be used.
 * It supports `basic`, `digest`, `kerberos`, `none`, `ntlm` and `spnego`.

### Result
* HttpClient object

### Example
```javascript
var request = require('http-client');
var future = request.post('http://somenet.com/post')
  .auth('user', 'passwd')
  .end();
```

## end

Send a request and return a Future object.

### Arguments
| argument    | type   | description       | optional |
|-------------|--------|-------------------|----------|

### Result
* Future object of HttpResult.

### Example
```javascript
var request = require('http-client');
var future = request.post('http://somenet.com/post')
  .set({'some-header': 'some-header-value'})
  .send({'form': 'data'})
  .end();
future.onComplete(function (res) {
  // res is a HttpResult object 
  console.log(res.body);
});
```

# HttpResult

The HttpResult class has following properties.

## status: Number

The status code of a result.

## statusText: String

The corresponding text for the status.

## headers: Object

Response header object.

## body: String

Response body.
