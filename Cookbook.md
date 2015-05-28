Feel free to contribute to Ramda Cookbook by adding a snippet you've found useful.

#### Pick values a from list by indexes

```js
// :: [i] → [a] → [a]
var pickIndexes = R.compose(R.values, R.pickAll);
pickIndexes([0, 2], ['a', 'b', 'c']); // => ['a', 'c']
```

[Source](https://github.com/ramda/ramda/issues/1123#issuecomment-106272868)