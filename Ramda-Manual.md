

* Introduction: Core features in Ramda
  * Small functions against common data structures
  * Immutability of user data
  * Avoiding side-effects
  * Composing functions
  * Currying everywhere
  * Dispatching
* Working with functions
  * Currying
  * Combining functions: `compose*`, `pipe*`, `converge`, `useWith`
  * Changing signatures: `flip`, `partial`, `lift`, `nAry`, `apply`, `unapply`
  * Calling functions: `apply`, `call`, `bind`, `memoize`
  * Adding additional functionality: `tap`, `wrap`, `invoker` 
* Working with lists
    * What is a list?
    * Arrays as lists
    * Strings as (sometimes) close-enough
  * Building lists: `range`, `repeat`, `times`, `keys`, `toPairs`
  * Slicing and dicing lists: `take`, `drop`, `append`, `prepend`, `concat`
  * Tweaking lists: `adjust`, `update`
  * List to list transformations: `map`, `pluck`, `filter`, `aperture`, `uniq`, `zip`, `partition`
  * Transforming lists to single values: `reduce`, `find`, `nth`, `all`/`any`
* Working with objects
  * Creating objects: `fromPairs`, `createMapEntry`, `merge`, `clone`
  * Retrieving object properties: `prop`, `path`, `pick`, `omit, 
  * Testing object properties: `propEq`, `has`, `where`
  * Altering object properties: `assoc`, `dissoc`
  * Transforming objects: `mapObj`, `project`, `evolve` 
* Working with strings -- TODO
* Working with numbers
  * A note on operators and the placeholder
  * _unary_: `dec`, `inc`, `negate` 
  * _binary_: `add`, `subract`, `modulo`, `multiply`, `divide`
  * _variadic_: `mean`, `median`, `product`, `sum`
* Working with logic and flow
  * Combining values: `and`, `or`, `not`
  * Combining predicates: `both`, `either`, `complement`, `allPass`, `anyPass`
  * Control flow: `ifElse`, `cond`
* Miscellaneous other functions in Ramda -- TODO
* Advanced constructs in Ramda
  * The fantasy land of algebraic data types
  * Transducers
  * Lenses
* Other libraries - How do they work with or compare to Ramda?
  * Uncommon features in Ramda
    * parameter order
    * no index in callbacks
    * mutation-free
  * Sanctuary
  * Immutable, mori
  * Lazy, lz, Highland
  * Bacon, RxJs, Flyd
  * Underscore, lodash
  * allong.es, wu, fkit, fn, Bilby?

