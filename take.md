Keep first n entries only (default order).

> Similar: [take], [drop].

<br>

```javascript
function take(x, n)
// x: lists
// n: number of entries [1]
```

```javascript
const xlists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [1, 2, 3, 4]];
xlists.take(x, 2).map(c => [...c]);
// → [ [ 'a', 'b' ], [ 1, 2 ] ]

xlists.take(x, 3).map(c => [...c]);
// → [ [ 'a', 'b', 'c' ], [ 1, 2, 3 ] ]
```

<br>
<br>


## References

- [Data.List.take: Haskell](https://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html#v:take)
- [Array.prototype.slice: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
- [_.take: lodash](https://lodash.com/docs/4.17.15#take)
- [Array.to: sugarjs](https://sugarjs.com/docs/#/Array/to)


[take]: https://github.com/nodef/extra-lists/wiki/take
[drop]: https://github.com/nodef/extra-lists/wiki/drop
