List all keys.

> Similar: [randomKey], [keys], [has].

<br>

```javascript
function keys(x)
// x: lists
```

```javascript
const xlists = require('extra-lists');

var x = [['a', 'b', 'c'], [1, 2, 3]];
[...xlists.keys(x)];
// → [ 'a', 'b', 'c' ]
```

<br>
<br>


## References

- [Array.prototype.values: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/values)


[randomKey]: https://github.com/nodef/extra-lists/wiki/randomKey
[keys]: https://github.com/nodef/extra-lists/wiki/keys
[has]: https://github.com/nodef/extra-lists/wiki/isKey
