# Related Classes

* [[File Class]]

# Using File System Module

* Use `require` to load the module

```javascript
var fs = require('fs');
```

# Module Methods

## writeFile

### Arguments
| argument  | type   | description          | optional |
|-----------|--------|----------------------|----------|
| filename  | String | name or path of file | required |
| data      | String | data to be saved     | required |
| options   | Object | [options](#options)  | optional |

### Options
* encoding `String` default = 'UTF-8'
 * [Supported Encodings](http://docs.oracle.com/javase/7/docs/technotes/guides/intl/encoding.doc.html)
* mode `Number` default = 438 (aka 0666 in Octal)

### Result
* Future object

### Example
```javascript
var result = fs.writeFile('message.txt', 'Hello Node', {encoding: 'UTF-8', mode: 0666});
result.onSuccess(function () {
  console.log('Success!');
});
```

## readFile

### Arguments
| argument  | type   | description            | optional |
|-----------|--------|------------------------|----------|
| filename  | String | name or path of file   | required |
| options   | Object | [options](#options-1)  | optional |

### Options
* encoding `String` default = 'UTF-8'
 * [Supported Encodings](http://docs.oracle.com/javase/7/docs/technotes/guides/intl/encoding.doc.html)

### Result
* Future object
 * data `String`

### Example
```javascript
var result = fs.readFile('message.txt', {encoding: 'UTF-8'});
result.onSuccess(function (data) {
  console.log(data);
});
```

## readdir

### Arguments
| argument  | type   | description            | optional |
|-----------|--------|------------------------|----------|
| path      | String | name or path of file   | required |

### Result
* Future object
 * data `Array[File]`
 * [[File Class]] reference

### Example
```javascript
var result = fs.readdir('.');
result.onSuccess(function (files) {
  files.foreach(function (file) {
    console.log(file.path);
  });
});
```