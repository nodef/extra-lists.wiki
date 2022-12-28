Append entries from all lists, preferring last.

<br>

```javascript
function concat(...xs)
// xs: all lists
```

```javascript
const xlists = require('extra-lists');

var x = [['a', 'b'], [1, 2]];
var y = [['c', 'd'], [3, 4]];
xlists.concat(x, y).map(c => [...c]);
// → [ [ 'a', 'b', 'c', 'd' ], [ 1, 2, 3, 4 ] ]

var z = [['d', 'e'], [40, 50]];
// → [ [ 'a', 'b', 'c', 'd', 'd', 'e' ], [ 1, 2, 3, 4, 40, 50 ] ]
```

<br>
<br>


## References

- [Array.prototype.concat: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/concat)
- [Array.add: sugarjs](https://sugarjs.com/docs/#/Array/add)
