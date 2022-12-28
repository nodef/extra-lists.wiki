Exchange two values.

<br>

```javascript
function swap(x, k, l)
// x: lists
// k: a key
// l: another key
```

```javascript
const xlists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [1, 2, 3, 4]];
xlists.swap(x, 'a', 'b').map(c => [...c]);
// → [ [ 'b', 'a', 'c', 'd' ], [ 1, 2, 3, 4 ] ]

xlists.swap(x, 'a', 'd').map(c => [...c]);
// → [ [ 'd', 'b', 'c', 'a' ], [ 1, 2, 3, 4 ] ]
```

<br>
<br>


## References

- [List-Extra.swapAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#swapAt)
- [Collections.swap: Java](https://docs.oracle.com/javase/7/docs/api/java/util/Collections.html#swap(java.util.List,%20int,%20int))
- [pure-swap: @alferov](https://www.npmjs.com/package/pure-swap)
