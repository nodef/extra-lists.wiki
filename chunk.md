Break lists into chunks of given size.

<br>

```javascript
function chunk(x, n, s)
// x: lists
// n: chunk size [1]
// s: chunk step [n]
```

```javascript
const xlists = require('extra-lists');

var x = [
  ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h'],
  [1, 2, 3, 4, 5, 6, 7, 8]
];
xlists.chunk(x, 3);
// → [
// →   [ [ 'a', 'b', 'c' ], [ 1, 2, 3 ] ],
// →   [ [ 'd', 'e', 'f' ], [ 4, 5, 6 ] ],
// →   [ [ 'g', 'h' ], [ 7, 8 ] ]
// → ]

xlists.chunk(x, 2, 3);
// → [
// →   [ [ 'a', 'b' ], [ 1, 2 ] ],
// →   [ [ 'd', 'e' ], [ 4, 5 ] ],
// →   [ [ 'g', 'h' ], [ 7, 8 ] ]
// → ]

xlists.chunk(x, 4, 3);
// → [
// →   [ [ 'a', 'b', 'c', 'd' ], [ 1, 2, 3, 4 ] ],
// →   [ [ 'd', 'e', 'f', 'g' ], [ 4, 5, 6, 7 ] ],
// →   [ [ 'g', 'h' ], [ 7, 8 ] ]
// → ]
```

<br>
<br>


## References

- [List-Extra.groupsOf: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#groupsOf)
- [iterable_chunk: PHP](https://www.php.net/manual/en/function.iterable-chunk.php)
- [array_chunk: PHP](https://www.php.net/manual/en/function.array-chunk.php)
- [str_split: PHP](https://www.php.net/manual/en/function.str-split.php)
- [numpy.split: Python](https://docs.scipy.org/doc/numpy/reference/generated/numpy.split.html)
- [_.chunk: lodash](https://lodash.com/docs/4.17.15#chunk)
- [Array.inGroupsOf: sugarjs](https://sugarjs.com/docs/#/Array/inGroupsOf)
- [Array.inGroups: sugarjs](https://sugarjs.com/docs/#/Array/inGroups)
- [even-chunks: @addaleax](https://www.npmjs.com/package/even-chunks)
- [chunk: @ryancole](https://www.npmjs.com/package/chunk)
- [iterable.chunk: @zhiyelee](https://www.npmjs.com/package/iterable.chunk)
- [chunk-iterable: @haio](https://www.npmjs.com/package/chunk-iterable)
