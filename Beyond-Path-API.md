# Using Path Module

* Use `require` to load the module

```javascript
var path = require('path');
```

* The module design is exactly same with [one of Node.js](http://nodejs.org/api/path.html).

# Module Methods

## normalize

### Arguments
| argument  | type   | description   | optional |
|-----------|--------|---------------|----------|
| path      | String | a string path | required |

### Result
* A normalized path. String

### Example
```javascript
path.normalize('/foo/bar//baz/asdf/quux/..')
// returns
'/foo/bar/baz/asdf'
```

## join

### Arguments
| argument   | type   | description    | optional        |
|------------|--------|----------------|-----------------|
| paths*     | String | a string paths | variable-length |

### Result
* A joined path. Normalized. String

### Example
```javascript
path.join('/foo', 'bar', 'baz/asdf', 'quux', '..')
// returns
'/foo/bar/baz/asdf'
```

## resolve

### Arguments
| argument   | type   | description           | optional        |
|------------|--------|-----------------------|-----------------|
| from*      | String | paths to be prepended | variable-length |
| to         | String | a path to be resolved | required        |

### Result
* A resolved path. Normalized. String

### Example
```javascript
path.resolve('/foo/bar', './baz')
// returns
'/foo/bar/baz'

path.resolve('/foo/bar', '/tmp/file/')
// returns
'/tmp/file'

path.resolve('wwwroot', 'static_files/png/', '../gif/image.gif')
// if currently in /home/myself/node, it returns
'/home/myself/node/wwwroot/static_files/gif/image.gif'
```

## relative

### Arguments
| argument   | type   | description                      | optional |
|------------|--------|----------------------------------|----------|
| from       | String | a path to derive the result from | required |
| to         | String | a path to derive the result to   | required |

### Result
* A relativized path. String

### Example
```javascript
path.relative('/data/orandea/test/aaa', '/data/orandea/impl/bbb')
// returns
'../../impl/bbb'
```

## dirname

### Arguments
| argument   | type   | description | optional |
|------------|--------|-------------|----------|
| path       | String | a path      | required |

### Result
* A dirname of the path. String

### Example
```javascript
path.dirname('/foo/bar/baz/asdf/quux')
// returns
'/foo/bar/baz/asdf'
```

## basename

### Arguments
| argument   | type   | description                | optional |
|------------|--------|----------------------------|----------|
| path       | String | a path                     | required |
| ext        | String | an extension to be removed | optional |

### Result
* A basename of the path with the extension removed. String

### Example
```javascript
path.basename('/foo/bar/baz/asdf/quux.html')
// returns
'quux.html'

path.basename('/foo/bar/baz/asdf/quux.html', '.html')
// returns
'quux'
```

## extname

### Arguments
| argument   | type   | description                | optional |
|------------|--------|----------------------------|----------|
| path       | String | a path                     | required |

### Result
* A extension of the path. String

### Example
```javascript
path.extname('index.html')
// returns
'.html'

path.extname('index.coffee.md')
// returns
'.md'

path.extname('index.')
// returns
'.'

path.extname('index')
// returns
''
```

# Module Property

## sep

* A separator used in the environment.

### Example

```javascript
// Unix
'foo/bar/baz'.split(path.sep)
// returns
['foo', 'bar', 'baz']

// Windows
'foo\\bar\\baz'.split(path.sep)
// returns
['foo', 'bar', 'baz']
```

## delimiter

* A path delimiter used in the environment.

### Example

```javascript
// Unix
console.log(process.env.PATH)
// '/usr/bin:/bin:/usr/sbin:/sbin:/usr/local/bin'

process.env.PATH.split(path.delimiter)
// returns
['/usr/bin', '/bin', '/usr/sbin', '/sbin', '/usr/local/bin']

// Windows
console.log(process.env.PATH)
// 'C:\Windows\system32;C:\Windows;C:\Program Files\nodejs\'

process.env.PATH.split(path.delimiter)
// returns
['C:\Windows\system32', 'C:\Windows', 'C:\Program Files\nodejs\']
```