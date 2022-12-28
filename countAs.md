Count occurrences of values.

> Alternatives: [count], [countAs].

<br>

```javascript
function countAs(x, fm)
// x:  lists
// fm: map function (v, k, x)
```

```javascript
const xlists = require('extra-lists');

var x = [['a', 'b', 'c', 'd', 'e'], [1, 1, 2, 2, 4]];
xlists.countAs(x);
// → Map(3) { 1 => 2, 2 => 2, 4 => 1 }

var x = [['a', 'b', 'c', 'd'], [1, 2, 3, 4]];
xlists.countAs(x, v => v % 2);
// → Map(2) { 1 => 2, 0 => 2 }
```

<br>
<br>


## References

- [List-Extra.count: elm](https://package.elm-lang.org/packages/elm-community/list-extra/7.1.0/List-Extra#count)
- [_.countBy: lodash](https://lodash.com/docs/4.17.15#countBy)
- [count-iterable-values: @zeke](https://www.npmjs.com/package/count-iterable-values)


[count]: https://github.com/nodef/extra-lists/wiki/count
[countAs]: https://github.com/nodef/extra-lists/wiki/countAs
