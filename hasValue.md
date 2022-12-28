Check if lists has a value.

> Alternatives: [has], [hasValue], [hasEntry], [hasSubset], [hasPath].<br>
> Similar: [randomValue], [values], [hasValue].

<br>

```javascript
function hasValue(x, v, fc, fm)
// x:  lists
// v:  search value
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const xlists = require('extra-lists');

var x = [['a', 'b', 'c'], [1, 2, -3]];
xlists.hasValue(x, 3);
// → false

xlists.hasValue(x, 3, (a, b) => Math.abs(a) - Math.abs(b));
// → true

xlists.hasValue(x, 3, null, v => Math.abs(v));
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
[randomValue]: https://github.com/nodef/extra-lists/wiki/randomValue
[values]: https://github.com/nodef/extra-lists/wiki/values
