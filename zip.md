Combine matching entries from all lists.

> Similar: [cartesianProduct], [zip].

<br>

```javascript
function zip(xs, fm, ft, vd?)
// xs: all lists
// fm: map function (vs, k)
// ft: end function (dones) [some]
// vd: default value
```

```javascript
const xlists = require('extra-lists');
const array = require('extra-array');

var x = [['a', 'b', 'c'], [1, 2, 3]];
var y = [['a', 'b'], [10, 20]];
xlists.zip([x, y]).map(c => [...c]);
// → [ [ 'a', 'b' ], [ [ 1, 10 ], [ 2, 20 ] ] ] (shortest)

xlists.zip([x, y], ([a, b]) => a + b).map(c => [...c]);
// → [ [ 'a', 'b' ], [ 11, 22 ] ]

xlists.zip([x, y], null, array.some).map(c => [...c]);
// → [ [ 'a', 'b' ], [ [ 1, 10 ], [ 2, 20 ] ] ] (shortest)

xlists.zip([x, y], null, array.every, 0).map(c => [...c]);
// → [ [ 'a', 'b', 'c' ], [ [ 1, 10 ], [ 2, 20 ], [ 3, 0 ] ] ] (longest)
```

<br>
<br>


## References

- [Data.List.zipWith: Haskell](http://hackage.haskell.org/package/base-4.12.0.0/docs/Data-List.html#v:zipWith)
- [List-Extra.zip: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#zip)
- [zip: Python](https://www.programiz.com/python-programming/methods/built-in/zip)
- [itertools.zip_longest: Python](https://docs.python.org/3/library/itertools.html#itertools.zip_longest)
- [zip: Ruby](https://apidock.com/ruby/Array/zip)
- [_.zip: lodash](https://lodash.com/docs/4.17.15#zip)
- [_.zipWith: lodash](https://lodash.com/docs/4.17.15#zipWith)
- [Array.zip: sugarjs](https://sugarjs.com/docs/#/Array/zip)


[cartesianProduct]: https://github.com/nodef/extra-lists/wiki/cartesianProduct
[zip]: https://github.com/nodef/extra-lists/wiki/zip
