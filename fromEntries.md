Convert lists to entries.

<br>

```javascript
function fromEntries(x)
// x: entries
```

```javascript
const xlists = require('extra-lists');

var es = [['a', 1], ['b', 2], ['c', 3]];
xlists.fromEntries(es).map(c => [...c]);
// → [ [ 'a', 'b', 'c' ], [ 1, 2, 3 ] ]
```

<br>
<br>


## References

- [Array.prototype.entries: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries)
