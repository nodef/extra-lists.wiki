Pick an arbitrary key.

> Similar: [randomKey], [keys], [has].

<br>

```javascript
function randomKey(x, fr)
// x:  lists
// fr: random number generator ([0, 1))
```

```javascript
const xlists = require('extra-lists');

var x = [['a', 'b', 'c'], [1, 2, 3]];
xlists.randomKey(x);
// → 'c'

xlists.randomKey(x);
// → 'b'
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)


[randomKey]: https://github.com/nodef/extra-lists/wiki/randomKey
[keys]: https://github.com/nodef/extra-lists/wiki/keys
[has]: https://github.com/nodef/extra-lists/wiki/isKey
