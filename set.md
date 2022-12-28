Set value at key.

> Similar: [get], [set], [remove].

<br>

```javascript
function set(x, k, v)
// x: lists
// k: key
// v: value
```

```javascript
const xlists = require('extra-lists');

var x = [['a', 'b', 'c', 'd'], [2, 4, 6, 8]];
xlists.set(x, 'b', 40);
// → [ [ 'a', 'b', 'c', 'd' ], [ 2, 40, 6, 8 ] ]

xlists.set(x, 'd', 80);
// → [ [ 'a', 'b', 'c', 'd' ], [ 2, 4, 6, 80 ] ]
```

<br>
<br>


## References

- [List-Extra.updateAt: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#updateAt)
- [List.set: Java](https://docs.oracle.com/javase/7/docs/api/java/util/List.html#set(int,%20E))


[set]: https://github.com/nodef/extra-lists/wiki/set
[get]: https://github.com/nodef/extra-lists/wiki/get
[remove]: https://github.com/nodef/extra-lists/wiki/remove
