Pick an arbitrary value.

> Similar: [randomValue], [values], [hasValue].

<br>

```javascript
function randomValue(x, fr)
// x:  lists
// fr: random number generator ([0, 1))
```

```javascript
const xlists = require('extra-lists');

var x = [['a', 'b', 'c'], [1, 2, 3]];
xlists.randomValue(x);
// → 3

xlists.randomValue(x);
// → 2
```

<br>
<br>


## References

- [Array.sample: sugarjs](https://sugarjs.com/docs/#/Array/sample)


[randomValue]: https://github.com/nodef/extra-lists/wiki/randomValue
[values]: https://github.com/nodef/extra-lists/wiki/values
[hasValue]: https://github.com/nodef/extra-lists/wiki/isValue
