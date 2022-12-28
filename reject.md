Discard entries which pass a test.

> Similar: [map], [reduce], [filter], [filterAt], [reject], [rejectAt].

<br>

```javascript
function reject(x, ft)
// x:  lists
// ft: test function (v, k, x)
```

```javascript
const xlists = require('extra-lists');

var x = [['a', 'b', 'c', 'd', 'e'], [1, 2, 3, 4, 5]];
xlists.reject(x, v => v % 2 === 1);
// → [ [ 'b', 'd' ], [ 2, 4 ] ]

xlists.reject(x, v => v % 2 === 0);
// → [ [ 'a', 'c', 'e' ], [ 1, 3, 5 ] ]
```

<br>
<br>


## References

- [Data.List.filter: Haskell](https://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:filter)
- [Array.prototype.filter: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
- [array_filter: PHP](https://www.php.net/manual/en/function.array-filter.php)
- [_.remove: lodash](https://lodash.com/docs/4.17.15#remove)
- [_.without: lodash](https://lodash.com/docs/4.17.15#without)
- [_.compact: lodash](https://lodash.com/docs/4.17.15#compact)
- [_.pull: lodash](https://lodash.com/docs/4.17.15#pull)
- [_.pullAll: lodash](https://lodash.com/docs/4.17.15#pullAll)
- [_.pullAllBy: lodash](https://lodash.com/docs/4.17.15#pullAllBy)
- [_.pullAllWith: lodash](https://lodash.com/docs/4.17.15#pullAllWith)
- [Array.filter: sugarjs](https://sugarjs.com/docs/#/Array/filter)
- [Array.exclude: sugarjs](https://sugarjs.com/docs/#/Array/exclude)
- [Array.compact: sugarjs](https://sugarjs.com/docs/#/Array/compact)
- [array-tools.where: @75lb](https://www.npmjs.com/package/array-tools)


[reject]: https://github.com/nodef/extra-lists/wiki/reject
[map]: https://github.com/nodef/extra-lists/wiki/map
[reduce]: https://github.com/nodef/extra-lists/wiki/reduce
[filter]: https://github.com/nodef/extra-lists/wiki/filter
[filterAt]: https://github.com/nodef/extra-lists/wiki/filterAt
[rejectAt]: https://github.com/nodef/extra-lists/wiki/rejectAt
