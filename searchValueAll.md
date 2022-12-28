Find keys with given value.

> Alternatives: [searchValue], [searchValueAll].<br>
> Similar: [search], [searchValue].

<br>

```javascript
function searchValueAll(x, v, fc, fm)
// x:  lists
// v:  search value
// fc: compare function (a, b)
// fm: map function (v, k, x)
```

```javascript
const xlists = require('extra-lists');

var x = [['a', 'b', 'c', 'd', 'e'], [1, -2, 3, 2, 5]];
[...xlists.searchValueAll(x, 2)];
// → [ 'd' ]                                ^

[...xlists.searchValueAll(x, 2, (a, b) => Math.abs(a) - Math.abs(b))];
// → [ 'b', 'd' ]      ^                    ^

[...xlists.searchValueAll(x, 2, null, v => Math.abs(v))];
// → [ 'b', 'd' ]      ^                    ^
```

<br>
<br>


## References

- [List-Extra.elemIndices: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndices)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)


[searchValue]: https://github.com/nodef/extra-lists/wiki/searchValue
[searchValueAll]: https://github.com/nodef/extra-lists/wiki/searchValueAll
[search]: https://github.com/nodef/extra-lists/wiki/search
