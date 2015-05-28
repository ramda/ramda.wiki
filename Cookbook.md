Feel free to contribute to Ramda Cookbook by adding a snippet you've found useful.

#### Pick values a from list by indexes

```js
// :: [i] → [a] → [a]
var pickIndexes = R.compose(R.values, R.pickAll);
pickIndexes([0, 2], ['a', 'b', 'c']); // => ['a', 'c']
```

[Source](https://github.com/ramda/ramda/issues/1123#issuecomment-106272868)

#### Create a [`list`](https://clojuredocs.org/clojure.core/list) function

```js
var list = R.unapply(R.identity);
list(1, 2, 3); // => [1, 2, 3]
```

#### Mess with the DOM

```js
// Get all descendants that match selector
//:: String, Node -> NodeList
// Note: NodeList is array-like so you can run ramda list functions on it.
var cssQuery = R.curry(function(selector, el){
    return el.querySelectorAll(selector);
});

// Mutate style properties on an element
//:: String, String, Element -> Element
var setStyle = R.curry(function(key, val, el){
    el.style[key] = val;
    return el;
});

//Make all paragraphs and anchors red
R.pipe(
    cssQuery('a, p'),
    R.map(setStyle('color', 'red'))
)(document)
```