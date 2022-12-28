Check if lists has a key.

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [randomKey], [keys], [has].

<br>

```javascript
function has(x, k)
// x: lists
// k: search key
```

```javascript
const xlists = require('extra-lists');

var x = [['a', 'b', 'c'], [1, 2, -3]];
xlists.has(x, 'd');
// → false

xlists.has(x, 'c');
// → true
```

<br>
<br>


## References

- [Array.prototype.includes: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [array-tools.contains: @75lb](https://www.npmjs.com/package/array-tools)


[has]: https://github.com/nodef/extra-lists/wiki/has
[hasValue]: https://github.com/nodef/extra-lists/wiki/hasValue
[hasEntry]: https://github.com/nodef/extra-lists/wiki/hasEntry
[hasSubset]: https://github.com/nodef/extra-lists/wiki/hasSubset
[hasPath]: https://github.com/nodef/extra-lists/wiki/hasPath
[randomKey]: https://github.com/nodef/extra-lists/wiki/randomKey
[keys]: https://github.com/nodef/extra-lists/wiki/keys
