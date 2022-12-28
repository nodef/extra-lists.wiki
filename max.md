Find largest value.

> Similar: [min], [max], [range].

<br>

```javascript
function max(x, fc, fm)
// x:  lists
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const xlists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [1, 2, -3, -4]];
xlists.max(x);
// → 2

xlists.max(x, (a, b) => Math.abs(a) - Math.abs(b));
// → -4

xlists.max(x, null, v => Math.abs(v));
// → -4
```

<br>
<br>


## References

- [Math.max: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)
- [Array.max: sugarjs](https://sugarjs.com/docs/#/Array/max)


[min]: https://github.com/nodef/extra-lists/wiki/min
[max]: https://github.com/nodef/extra-lists/wiki/max
[range]: https://github.com/nodef/extra-lists/wiki/range
