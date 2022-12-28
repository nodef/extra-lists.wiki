Gets values at keys.

> Alternatives: [get], [getAll], [getPath].<br>
> Similar: [get], [set], [remove].

<br>

```javascript
function getAll(x, ks)
// x:  lists
// ks: keys
```

```javascript
const xlists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [2, 4, 6, 8]];
xlists.getAll(x, ['b', 'd']);
// → [ 4, 8 ]

xlists.getAll(x, ['e']);
// → [ undefined ]
```

<br>
<br>


## References

- [ArrayList.get: Java](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#get(int))
- [_.nth: lodash](https://lodash.com/docs/4.17.15#nth)
- [Array.at: sugarjs](https://sugarjs.com/docs/#/Array/at)


[get]: https://github.com/nodef/extra-lists/wiki/get
[set]: https://github.com/nodef/extra-lists/wiki/set
[remove]: https://github.com/nodef/extra-lists/wiki/remove
[getAll]: https://github.com/nodef/extra-lists/wiki/getAll
[getPath]: https://github.com/nodef/extra-lists/wiki/getPath
