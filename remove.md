Remove value at key.

> Similar: [get], [set], [remove].

<br>

```javascript
function remove(x, k)
// x: lists
// k: key
```

```javascript
const xlists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [2, 4, 6, 8]];
xlists.remove(x, 'b');
// → [ [ 'a', 'c', 'd' ], [ 2, 6, 8 ] ]

xlists.remove(x, 'd');
// → [ [ 'a', 'b', 'c' ], [ 2, 4, 6 ] ]
```

<br>
<br>


## References

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))


[remove]: https://github.com/nodef/extra-lists/wiki/remove
[get]: https://github.com/nodef/extra-lists/wiki/get
[set]: https://github.com/nodef/extra-lists/wiki/set
