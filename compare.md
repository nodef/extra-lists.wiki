Compare two lists.

> Similar: [compare], [isEqual].

<br>

```javascript
function compare(x, y, fc, fm)
// x:  lists
// y:  another lists
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const xlists = require('extra-lists');

var x = [['a', 'b'], [1, 2]];
var y = [['a', 'b', 'c'], [1, 2, 3]];
xlists.compare(x, y);
// → -1

var y = [['a', 'b'], [1, 2]];
xlists.compare(x, y);
// → 0

var y = [['a', 'b'], [1, -2]];
xlists.compare(x, y);
// → 1

xlists.compare(x, y, (a, b) => Math.abs(a) - Math.abs(b));
// → 0

xlists.compare(x, y, null, v => Math.abs(v));
// → 0
```

<br>
<br>


## References

- [String.prototype.localeCompare: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare)
- [string::compare: cplusplus](http://www.cplusplus.com/reference/string/string/compare/)
- [String.Compare: .NET](https://docs.microsoft.com/en-us/dotnet/api/system.string.compare?view=netframework-4.8)


[compare]: https://github.com/nodef/extra-lists/wiki/compare
[isEqual]: https://github.com/nodef/extra-lists/wiki/isEqual
