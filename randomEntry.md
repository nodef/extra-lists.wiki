Pick an arbitrary entry.

> Similar: [randomEntry], [hasEntry].

<br>

```javascript
function randomEntry(x, fr)
// x:  lists
// fr: random number generator ([0, 1))
```

```javascript
const xlists = require('extra-lists');

var x = [['a', 'b', 'c'], [1, 2, 3]];
xlists.randomEntry(x);
// → [ 'c', 3 ]

xlists.randomEntry(x);
// → [ 'b', 2 ]
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)


[randomEntry]: https://github.com/nodef/extra-lists/wiki/randomEntry
[hasEntry]: https://github.com/nodef/extra-lists/wiki/isEntry
