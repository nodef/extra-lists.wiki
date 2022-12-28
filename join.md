Join lists together into a string.

<br>

```javascript
function join(x, sep, asc)
// x:   lists
// sep: separator [,]
// asc: associator [=]
```

```javascript
const xlists = require('extra-lists');

var x = [['a', 'b', 'c'], [1, 2, 3]];
xlists.join(x);
// → 'a=1,b=2,c=3'

xlists.join(x, ', ', ' => ');
// → 'a => 1, b => 2, c => 3'
```

<br>
<br>


## References

- [Array.prototype.join: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join)
