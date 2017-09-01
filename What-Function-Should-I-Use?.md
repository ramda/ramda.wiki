Ramda has nearly 200 functions so it can sometimes be difficult to know what to use and when. This is a non-exhaustive list of common actions you may wish to perform and the functions that are most likely to be suited to the task.

| Type | Action | Function
| --- | --- | --- |
| List | I want to change every value | [map]
| | I want to receive the index of each element along with the value when iterating over a list | [addIndex]
| | I want to pull a property off each value | [pluck]
| | I want to select values based on custom logic | [filter]
| | I want to select values from a specific index range | [slice]
| | I want to select values from the start | [take]
| | I want to select values from the start based on custom logic | [takeWhile]
| | I want to select values from the end | [takeLast]
| | I want to select values from the end based on custom logic | [takeLastWhile]
| | I want to remove the last value | [init]
| | I want to remove specific values | [without]
| | I want to remove values based on custom logic | [reject]
| | I want to remove all duplicates | [uniq]
| | I want to remove all duplicates based on custom logic | [uniqWith]
| | I want to remove values from the start | [drop]
| | I want to remove values from the start based on custom logic | [dropWhile]
| | I want to remove values from the end | [dropLast]
| | I want to remove values from the end based on custom logic | [dropLastWhile]
| | I want to compute the sum | [sum]
| | I want to compute the product | [product]
| | I want to compute the average | [mean]
| | I want to compute the median | [median]
| | I want to compute based on custom logic and only output the final value | [reduce] / [reduceRight]
| | I want to compute based on custom logic and output the values as they are calculated | [scan]
| | I want to take the first value | [head]
| | I want to take the last value | [last]
| | I want to take a value from a specific index | [nth]
| | I want to take the first occurrence of a value based on custom logic | [find]
| | I want to take the last occurrence of a value based on custom logic | [findLast]
| | I want to know where the first occurrence of a value is | [indexOf]
| | I want to know where the first occurrence of a value is based on custom logic | [findIndex]
| | I want to know where the last occurrence of a value is | [lastIndexOf]
| | I want to know where the last occurrence of a value is based on custom logic | [findLastIndex]
| | I want to know if a condition is satisfied by all of the values | [all]
| | I want to know if a condition is satisfied by any of the values | [any]
| | I want to know if a condition is satisfied by none of the values | [none]
| | I want to replace a value at a specific index | [update]
| | I want to replace a value at a specific index based on custom logic | [adjust] / [lensPath]
| | I want to add a value at the start | [prepend]
| | I want to add a value at the end | [append]
| | I want to add a value at a specific index | [insert]
| | I want to add multiple values at a specific index | [insertAll]
| | I want to group values based on custom logic | [groupBy]
| | I want to know how many values it contains | [length]
| | I want a specific range of integer values | [range]
| | I want to split at a specific index | [splitAt]
| | I want to split based on custom logic | [splitWhen](http://ramdajs.com/0.23.0/docs/#splitWhen)
| | I want to split into chunks of a specific length |  [splitEvery]
| | I want to reverse | [reverse]
| | I want to sort | [sort]
| | I want to sort based on custom logic | [sortBy]
| | I want to concatenate two lists | [concat]
| | I want to find the common values in two lists | [intersection]
| | I want to find the common values in two lists based on custom logic | [intersectionWith]
| | I want to find the distinct values compared to another list | [difference]
| | I want to find the distinct values compared to another list based on custom logic | [differenceWith]
| | I want to combine two lists into a list of unique values | [union]
| | I want to combine two lists into a list of unique values based on custom logic | [unionWith]
| | I want to combine two lists into a list of pairs | [zip]
| | I want to combine two lists into a list of pairs based on custom logic | [zipWith]
|Object| I want to change every value | [map] / [mapObjIndexed]
| | I want to select a specific key's value | [prop] / [path]
| | I want to select a specific key's value or return a default if it is not found | [propOr] / [pathOr]
| | I want to select specific keys' values | [props]
| | I want to select specific keys | [pick] / [pickAll]
| | I want to select keys based on custom logic | [filter] / [pickBy]
| | I want to remove a specific key | [dissoc] / [dissocPath]
| | I want to remove specific keys | [omit]
| | I want to remove specific keys based on custom logic | [reject]
| | I want to add a specific key and value | [assoc] / [assocPath]
| | I want to replace a specific value based on custom logic | [lens] / [lensProp] / [lensPath]
| | I want to replace specific values based on custom logic | [evolve]
| | I want to know if a specific key is present | [has] / [hasIn]
| | I want to know if a specific key has a specific value | [propEq] / [pathEq]
| | I want to know if a specific key's value satisfies a custom predicate | [propSatisfies] / [pathSatisfies]
| | I want to know if specific keys have specific values | [whereEq]
| | I want to know if specific keys' values satisfy custom predicates | [where]
| | I want to list all the keys | [keys] / [keysIn]
| | I want to list all the values | [values] / [valuesIn]
| | I want to convert to a list of pairs | [toPairs] / [toPairsIn]
| | I want to know if two objects share the same key and value | [eqProps]
| | I want to create an object with a single key and value | [objOf]
| | I want to create an object with multiple keys and values | [zipObj]
| | I want to clone an object | [clone]
| | I want to merge two objects into one object | [merge]
| | I want to merge two objects into one object based on custom duplicate key logic | [mergeWith]
| | I want to merge more than two objects into one object | [mergeAll]
| Functions | I want to combine functions | [compose] / [pipe]
| | I want to combine promise returning functions | [composeP] / [pipeP]
| | I want to curry a function | [curry]
| | I want to partially apply a function | [partial] / [partialRight]
| | I want to uncurry a function | [uncurry]
| | I want to swap the argument order | [flip]
| | I want to apply a list of arguments | [apply]
| | I want to apply multiple functions to a single value and merge the results somehow | [converge]
| | I want to transform a function's arguments | [useWith]
| | I want to apply a list of functions to each argument and collect the results | [juxt]
| | I want to create a variadic function from one that takes an array | [unapply]
| | I want to restrict the number of accepted arguments to 1 | [unary]
| | I want to restrict the number of accepted arguments to 2 | [binary]
| | I want to restrict the number of accepted arguments to specific number | [nAry]
| | I want to return the supplied argument unchanged | [identity]
| | I want to turn a method into a function | [invoker]
| | I want to invoke a function only once | [once]
| | I want to inspect values without affecting them | [tap]
| | I want to bind to a specific context | [bind]
| | I want to lift a function | [lift] / [liftN]
| | I want to memoize | [memoize]
| Logic | I want to apply a function based on conditional logic | [ifElse] / [cond] / [unless] / [when]
| | I want to negate a value | [not]
| | I want to know if either of two values are truthy | [or]
| | I want to know if two values are truthy | [and]
| | I want to invert a predicate function | [complement]
| | I want to know if a value satisfies at least one of two predicates | [either]
| | I want to know if a value satisfies two predicates | [both]
| | I want to know if a value satisfies at least one of a list of predicates | [anyPass]
| | I want to know if a value satisfies at every one of a list of predicates | [allPass]
| | I want to produce an empty value | [empty]
| | I want to know if a value is empty | [isEmpty]
| Relation | I want to compare for value equality | [equals]
| | I want to compare for reference equality | [identical]
| | I want to know if a value is less than another | [lt]
| | I want to know if a value is less than or equal to another | [lte]
| | I want to know if a value is greater than another | [gt]
| | I want to know if a value is greater than or equal to another | [gte]
| | I want to find the smallest of two values | [min]
| | I want to find the smallest of two values based on custom logic | [minBy]
| | I want to find the largest of two values | [max]
| | I want to find the largest of two values based on custom logic | [maxBy]
| Maths | I want to increment a number by one | [inc]
| | I want to decrement a number by one | [dec]
| | I want to add two numbers | [add]
| | I want to subtract one number from another | [subtract]
| | I want to multiple two numbers | [multiply]
| | I want to divide one number by another | [divide]
| | I want to negate a number | [negate]
| | I want to divide one number by another and get the remainder | [modulo] / [mathMod]

[add]: http://ramdajs.com/docs/#add
[addIndex]: http://ramdajs.com/docs/#addIndex
[adjust]: http://ramdajs.com/docs/#adjust
[all]: http://ramdajs.com/docs/#all
[allPass]: http://ramdajs.com/docs/#allPass
[and]: http://ramdajs.com/docs/#and
[any]: http://ramdajs.com/docs/#any
[anyPass]: http://ramdajs.com/docs/#anyPass
[append]: http://ramdajs.com/docs/#append
[apply]: http://ramdajs.com/docs/#apply
[assocPath]: http://ramdajs.com/docs/#assocPath
[assoc]: http://ramdajs.com/docs/#assoc
[binary]: http://ramdajs.com/docs/#binary
[bind]: http://ramdajs.com/docs/#bind
[both]: http://ramdajs.com/docs/#both
[clone]: http://ramdajs.com/docs/#clone
[complement]: http://ramdajs.com/docs/#complement
[compose]: http://ramdajs.com/docs/#compose
[composeP]: http://ramdajs.com/docs/#composeP
[concat]: http://ramdajs.com/docs/#concat
[cond]: http://ramdajs.com/docs/#cond
[converge]: http://ramdajs.com/docs/#converge
[curry]: http://ramdajs.com/docs/#curry
[dec]: http://ramdajs.com/docs/#dec
[differenceWith]: http://ramdajs.com/docs/#differenceWith
[difference]: http://ramdajs.com/docs/#difference
[dissocPath]: http://ramdajs.com/docs/#dissocPath
[dissoc]: http://ramdajs.com/docs/#dissoc
[divide]: http://ramdajs.com/docs/#divide
[dropLastWhile]: http://ramdajs.com/docs/#dropLastWhile
[dropLast]: http://ramdajs.com/docs/#dropLast
[dropWhile]: http://ramdajs.com/docs/#dropWhile
[drop]: http://ramdajs.com/docs/#drop
[either]: http://ramdajs.com/docs/#either
[eqProps]: http://ramdajs.com/docs/#eqProps
[empty]: http://ramdajs.com/docs/#empty
[equals]: http://ramdajs.com/docs/#equals
[evolve]: http://ramdajs.com/docs/#evolve
[filter]: http://ramdajs.com/docs/#filter
[findIndex]: http://ramdajs.com/docs/#findIndex
[findLastIndex]: http://ramdajs.com/docs/#findLastIndex
[findLast]: http://ramdajs.com/docs/#findLast
[find]: http://ramdajs.com/docs/#find
[flip]: http://ramdajs.com/docs/#flip
[groupBy]: http://ramdajs.com/docs/#groupBy
[gt]: http://ramdajs.com/docs/#gt
[gte]: http://ramdajs.com/docs/#gte
[hasIn]: http://ramdajs.com/docs/#hasIn
[has]: http://ramdajs.com/docs/#has
[head]: http://ramdajs.com/docs/#head
[identical]: http://ramdajs.com/docs/#identical
[identity]: http://ramdajs.com/docs/#identity
[ifElse]: http://ramdajs.com/docs/#ifElse
[inc]: http://ramdajs.com/docs/#inc
[indexOf]: http://ramdajs.com/docs/#indexOf
[init]: http://ramdajs.com/docs/#init
[insertAll]: http://ramdajs.com/docs/#insertAll
[insert]: http://ramdajs.com/docs/#insert
[intersectionWith]: http://ramdajs.com/docs/#intersectionWith
[intersection]: http://ramdajs.com/docs/#intersection
[invoker]: http://ramdajs.com/docs/#invoker
[isEmpty]: http://ramdajs.com/docs/#isEmpty
[juxt]: http://ramdajs.com/docs/#juxt
[keysIn]: http://ramdajs.com/docs/#keysIn
[keys]: http://ramdajs.com/docs/#keys
[lastIndexOf]: http://ramdajs.com/docs/#lastIndexOf
[last]: http://ramdajs.com/docs/#last
[length]: http://ramdajs.com/docs/#length
[lensPath]: http://ramdajs.com/docs/#lensPath
[lensPath]: http://ramdajs.com/docs/#lensPath
[lensProp]: http://ramdajs.com/docs/#lensProp
[lens]: http://ramdajs.com/docs/#lens
[liftN]: http://ramdajs.com/docs/#liftN
[lift]: http://ramdajs.com/docs/#lift
[lt]: http://ramdajs.com/docs/#lt
[lte]: http://ramdajs.com/docs/#lte
[mapObjIndexed]: http://ramdajs.com/docs/#mapObjIndexed
[map]: http://ramdajs.com/docs/#map
[mathMod]: http://ramdajs.com/docs/#mathMod
[maxBy]: http://ramdajs.com/docs/#maxBy
[max]: http://ramdajs.com/docs/#max
[mean]: http://ramdajs.com/docs/#mean
[median]: http://ramdajs.com/docs/#median
[memoize]: http://ramdajs.com/docs/#memoize
[mergeAll]: http://ramdajs.com/docs/#mergeAll
[mergeWith]: http://ramdajs.com/docs/#mergeWith
[merge]: http://ramdajs.com/docs/#merge
[minBy]: http://ramdajs.com/docs/#minBy
[min]: http://ramdajs.com/docs/#min
[modulo]: http://ramdajs.com/docs/#modulo
[multiply]: http://ramdajs.com/docs/#multiply
[nAry]: http://ramdajs.com/docs/#nAry
[negate]: http://ramdajs.com/docs/#negate
[none]: http://ramdajs.com/docs/#none
[not]: http://ramdajs.com/docs/#not
[nth]: http://ramdajs.com/docs/#nth
[objOf]: http://ramdajs.com/docs/#objOf
[omit]: http://ramdajs.com/docs/#omit
[once]: http://ramdajs.com/docs/#once
[or]: http://ramdajs.com/docs/#or
[partialRight]: http://ramdajs.com/docs/#partialRight
[partial]: http://ramdajs.com/docs/#partial
[pathEq]: http://ramdajs.com/docs/#pathEq
[pathOr]: http://ramdajs.com/docs/#pathOr
[pathSatisfies]: http://ramdajs.com/docs/#pathSatisfies
[path]: http://ramdajs.com/docs/#path
[pickAll]: http://ramdajs.com/docs/#pickAll
[pickBy]: http://ramdajs.com/docs/#pickBy
[pick]: http://ramdajs.com/docs/#pick
[pipeP]: http://ramdajs.com/docs/#pipeP
[pipe]: http://ramdajs.com/docs/#pipe
[pluck]: http://ramdajs.com/docs/#pluck
[prepend]: http://ramdajs.com/docs/#prepend
[product]: http://ramdajs.com/docs/#product
[propEq]: http://ramdajs.com/docs/#propEq
[propOr]: http://ramdajs.com/docs/#propOr
[propSatisfies]: http://ramdajs.com/docs/#propSatisfies
[prop]: http://ramdajs.com/docs/#prop
[props]: http://ramdajs.com/docs/#props
[range]: http://ramdajs.com/docs/#range
[reduceRight]: http://ramdajs.com/docs/#reduceRight
[reduce]: http://ramdajs.com/docs/#reduce
[reject]: http://ramdajs.com/docs/#reject
[reverse]: http://ramdajs.com/docs/#reverse
[scan]: http://ramdajs.com/docs/#scan
[slice]: http://ramdajs.com/docs/#slice
[sortBy]: http://ramdajs.com/docs/#sortBy
[sort]: http://ramdajs.com/docs/#sort
[splitAt]: http://ramdajs.com/docs/#splitAt
[splitBy]: http://ramdajs.com/docs/#splitBy
[splitEvery]: http://ramdajs.com/docs/#splitEvery
[subtract]: http://ramdajs.com/docs/#subtract
[sum]: http://ramdajs.com/docs/#sum
[takeLastWhile]: http://ramdajs.com/docs/#takeLastWhile
[takeLast]: http://ramdajs.com/docs/#takeLast
[takeWhile]: http://ramdajs.com/docs/#takeWhile
[take]: http://ramdajs.com/docs/#take
[tap]: http://ramdajs.com/docs/#tap
[toPairsIn]: http://ramdajs.com/docs/#toPairsIn
[toPairs]: http://ramdajs.com/docs/#toPairs
[unapply]: http://ramdajs.com/docs/#unapply
[unary]: http://ramdajs.com/docs/#unary
[uncurry]: http://ramdajs.com/docs/#uncurry
[unionWith]: http://ramdajs.com/docs/#unionWith
[union]: http://ramdajs.com/docs/#union
[uniqWith]: http://ramdajs.com/docs/#uniqWith
[uniq]: http://ramdajs.com/docs/#uniq
[unless]: http://ramdajs.com/docs/#unless
[update]: http://ramdajs.com/docs/#update
[useWith]: http://ramdajs.com/docs/#useWith
[valuesIn]: http://ramdajs.com/docs/#valuesIn
[values]: http://ramdajs.com/docs/#values
[whereEq]: http://ramdajs.com/docs/#whereEq
[when]: http://ramdajs.com/docs/#when
[where]: http://ramdajs.com/docs/#where
[without]: http://ramdajs.com/docs/#without
[zipObj]: http://ramdajs.com/docs/#zipObj
[zipWith]: http://ramdajs.com/docs/#zipWith
[zip]: http://ramdajs.com/docs/#zip