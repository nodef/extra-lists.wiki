Check if value is lists.

<br>

```javascript
function is(v)
// v: value
```

```javascript
const xlists = require('extra-lists');

xlists.is([['a', 'b'], [1, 2]]);
// → true

xlists.is([[], []]);
// → true

xlists.is(1);
// → false
```

<br>
<br>


## References

- [Array.isArray: MDN web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/isArray)
- [Array.isArray: sugarjs](https://sugarjs.com/docs/#/ES5/Array/isArray)
