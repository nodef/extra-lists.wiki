Obtain keys present in any lists.

> Similar: [unionKeys], [intersectionKeys].

<br>

```javascript
function unionKeys(...xs)
// xs: all lists
```

```javascript
const xlists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [1, 2, 3, 4]];
var y = [['b', 'c', 'e'], [20, 30, 50]];
xlists.unionKeys(x, y);
// → Set(5) { 'a', 'b', 'c', 'd', 'e' }
```

<br>
<br>


## References

- [Data.Set.union: Haskell](http://hackage.haskell.org/package/containers-0.6.2.1/docs/Data-Set.html#v:union)
- [Set.union: Python](https://www.programiz.com/python-programming/methods/set/union)
- [_.union: lodash](https://lodash.com/docs/4.17.15#union)
- [_.unionBy: lodash](https://lodash.com/docs/4.17.15#unionBy)
- [_.unionWith: lodash](https://lodash.com/docs/4.17.15#unionWith)
- [Array.union: sugarjs](https://sugarjs.com/docs/#/Array/union)


[unionKeys]: https://github.com/nodef/extra-lists/wiki/unionKeys
[intersectionKeys]: https://github.com/nodef/extra-lists/wiki/intersectionKeys
