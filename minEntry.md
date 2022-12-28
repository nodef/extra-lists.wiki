Find smallest entry.

> Similar: [min], [max], [range].

<br>

```javascript
function minEntry(x, fc, fm)
// x:  lists
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const xlists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [1, 2, -3, -4]];
xlists.minEntry(x);
// → [ 'd', -4 ]

xlists.minEntry(x, (a, b) => Math.abs(a) - Math.abs(b));
// → [ 'a', 1 ]

xlists.minEntry(x, null, v => Math.abs(v));
// → [ 'a', 1 ]
```

<br>
<br>


## References

- [Math.min: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)
- [Array.min: sugarjs](https://sugarjs.com/docs/#/Array/min)


[min]: https://github.com/nodef/extra-lists/wiki/min
[max]: https://github.com/nodef/extra-lists/wiki/max
[range]: https://github.com/nodef/extra-lists/wiki/range
