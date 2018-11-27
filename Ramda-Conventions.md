This page gathers rules followed by Ramda developers that have sublimed over the years of creating the library. 

## Contents
- [Naming conventions](https://github.com/ramda/ramda/wiki/Ramda-Conventions#naming-conventions)
- [Designing a function](https://github.com/ramda/ramda/wiki/Ramda-Conventions#designing-a-function)

# Naming Conventions

## Determine between suffixes `With` and `By` for a name of a function properly

Function with the suffix `By` must take a unary function to derive information from data it needs to return a result.

```js
// Bad
minWith(x => mod(x), [-1, 2, 5, -7])

// Good
minBy(x => mod(x), [-1, 2, 5, -7])
```

On contrary, the suffix `With` is used for functions that take a function with arity greater than N where `N > 1` to be applied to N items from data above which the function operates.  
 
```js
// Bad
uniqBy((a, b) => length(a) === length(b))([[1, 2], '12', 1, 2])

// Good
uniqWith((a, b) => length(a) === length(b))([[1, 2], '12', 1, 2])
```

Notes: 
- Function [sortWith](https://ramdajs.com/docs/#sortWith) can take list of predicates.
- Neither [startsWith](https://ramdajs.com/docs/#startsWith) or [endsWith](https://ramdajs.com/docs/#endsWith) does apply this convention. 

### Reference
* [#65](https://github.com/ramda/ramda/issues/65)
* [#2706](https://github.com/ramda/ramda/issues/2706#issuecomment-440520479)

# Designing a function
## Always write pure functions

```js
// Bad
log('Hello') // logs to console

// Good
logBy(window.console)('Hello')
```

### Reference 
- [Pure function](https://en.wikipedia.org/wiki/Pure_function)
- [Functions that accept and return objects should respect frozenness #2238](https://github.com/ramda/ramda/issues/2238)

## Support currying

```js
// Bad
add(1, 2) !== add(1)(2)

// Good
add(1, 2) === add(1)(2)
```

### Reference
- [Currying](https://en.wikipedia.org/wiki/Currying)

## Prefer non-variadic functions over variadic

```js
// bad
sum(1, 2, 3) // 6

// good
sum([1, 2, 3]) // 6
```

## Use imperative constructs to improve performance

```js
// bad
const incAll = (xs) => xs.map(x => x + 1) 

// good
const incAll = (xs) => {
  let ys = [];
  for (let i = 0; i<xs.length; i++) {
    ys.push(xs[i] + 1);
  }
  return ys;
}
```

### Reference
- [jsperf](https://jsperf.com)
- [jsbench.me](https://jsbench.me)
- [JavaScript performance test](https://hackernoon.com/javascript-performance-test-for-vs-for-each-vs-map-reduce-filter-find-32c1113f19d7)

## Determine if your function should support transducers
Ramda's often overlooked feature is support for transducers. Take in consideration if your function should support it too.
 
### Reference
- [all](https://ramdajs.com/docs/#all), [any](https://ramdajs.com/docs/#any), [aperture](https://ramdajs.com/docs/#all), [chain](https://ramdajs.com/docs/#all), [countBy](https://ramdajs.com/docs/#all), ...
- [Transducers are coming](http://blog.cognitect.com/blog/2014/8/6/transducers-are-coming)
- [The Transducer Protocol](https://github.com/cognitect-labs/transducers-js#the-transducer-protocol)


