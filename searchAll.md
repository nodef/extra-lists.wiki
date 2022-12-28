Find keys of entries passing a test.

> Alternatives: [search], [searchAll].<br>
> Similar: [search], [searchValue].

<br>

```javascript
function searchAll(x, ft)
// x:  lists
// ft: test function (v, k, x)
```

```javascript
const xlists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [1, 2, 3, -2]];
[...xlists.searchAll(x, v => v === 2)];
// → [ 'b' ]           ^

[...xlists.searchAll(x, v => Math.abs(v) === 2)];
// → [ 'b', 'd' ]      ^                   ^
```

<br>
<br>


## References

- [List-Extra.elemIndices: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#elemIndices)
- [iterable-binsearch: @krisselden](https://www.npmjs.com/package/iterable-binsearch)
- [binarysearch: @soldair](https://www.npmjs.com/package/binarysearch)


[search]: https://github.com/nodef/extra-lists/wiki/search
[searchAll]: https://github.com/nodef/extra-lists/wiki/searchAll
[searchValue]: https://github.com/nodef/extra-lists/wiki/searchValue
