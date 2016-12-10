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
| | I want to know if all values are unique | [allUniq]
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
| | I want to split based on custom logic | [splitWhen](http://ramdajs.com/0.19.0/docs/#splitWhen)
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
| Logic | I want apply a function based on conditional logic | [ifElse] / [cond] / [unless] / [when]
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

[add]: http://ramdajs.com/0.19.0/docs/#add
[addIndex]: http://ramdajs.com/0.19.0/docs/#addIndex
[adjust]: http://ramdajs.com/0.19.0/docs/#adjust
[allUniq]: http://ramdajs.com/0.19.0/docs/#allUniq
[all]: http://ramdajs.com/0.19.0/docs/#all
[allPass]: http://ramdajs.com/0.19.0/docs/#allPass
[and]: http://ramdajs.com/0.19.0/docs/#and
[any]: http://ramdajs.com/0.19.0/docs/#any
[anyPass]: http://ramdajs.com/0.19.0/docs/#anyPass
[append]: http://ramdajs.com/0.19.0/docs/#append
[apply]: http://ramdajs.com/0.19.0/docs/#apply
[assocPath]: http://ramdajs.com/0.19.0/docs/#assocPath
[assoc]: http://ramdajs.com/0.19.0/docs/#assoc
[binary]: http://ramdajs.com/0.19.0/docs/#binary
[bind]: http://ramdajs.com/0.19.0/docs/#bind
[both]: http://ramdajs.com/0.19.0/docs/#both
[clone]: http://ramdajs.com/0.19.0/docs/#clone
[complement]: http://ramdajs.com/0.19.0/docs/#complement
[compose]: http://ramdajs.com/0.19.0/docs/#compose
[composeP]: http://ramdajs.com/0.19.0/docs/#composeP
[concat]: http://ramdajs.com/0.19.0/docs/#concat
[cond]: http://ramdajs.com/0.19.0/docs/#cond
[converge]: http://ramdajs.com/0.19.0/docs/#converge
[curry]: http://ramdajs.com/0.19.0/docs/#curry
[dec]: http://ramdajs.com/0.19.0/docs/#dec
[differenceWith]: http://ramdajs.com/0.19.0/docs/#differenceWith
[difference]: http://ramdajs.com/0.19.0/docs/#difference
[dissocPath]: http://ramdajs.com/0.19.0/docs/#dissocPath
[dissoc]: http://ramdajs.com/0.19.0/docs/#dissoc
[divide]: http://ramdajs.com/0.19.0/docs/#divide
[dropLastWhile]: http://ramdajs.com/0.19.0/docs/#dropLastWhile
[dropLast]: http://ramdajs.com/0.19.0/docs/#dropLast
[dropWhile]: http://ramdajs.com/0.19.0/docs/#dropWhile
[drop]: http://ramdajs.com/0.19.0/docs/#drop
[either]: http://ramdajs.com/0.19.0/docs/#either
[eqProps]: http://ramdajs.com/0.19.0/docs/#eqProps
[empty]: http://ramdajs.com/0.19.0/docs/#empty
[equals]: http://ramdajs.com/0.19.0/docs/#equals
[evolve]: http://ramdajs.com/0.19.0/docs/#evolve
[filter]: http://ramdajs.com/0.19.0/docs/#filter
[findIndex]: http://ramdajs.com/0.19.0/docs/#findIndex
[findLastIndex]: http://ramdajs.com/0.19.0/docs/#findLastIndex
[findLast]: http://ramdajs.com/0.19.0/docs/#findLast
[find]: http://ramdajs.com/0.19.0/docs/#find
[flip]: http://ramdajs.com/0.19.0/docs/#flip
[groupBy]: http://ramdajs.com/0.19.0/docs/#groupBy
[gt]: http://ramdajs.com/0.19.0/docs/#gt
[gte]: http://ramdajs.com/0.19.0/docs/#gte
[hasIn]: http://ramdajs.com/0.19.0/docs/#hasIn
[has]: http://ramdajs.com/0.19.0/docs/#has
[head]: http://ramdajs.com/0.19.0/docs/#head
[identical]: http://ramdajs.com/0.19.0/docs/#identical
[identity]: http://ramdajs.com/0.19.0/docs/#identity
[ifElse]: http://ramdajs.com/0.19.0/docs/#ifElse
[inc]: http://ramdajs.com/0.19.0/docs/#inc
[indexOf]: http://ramdajs.com/0.19.0/docs/#indexOf
[init]: http://ramdajs.com/0.19.0/docs/#init
[insertAll]: http://ramdajs.com/0.19.0/docs/#insertAll
[insert]: http://ramdajs.com/0.19.0/docs/#insert
[intersectionWith]: http://ramdajs.com/0.19.0/docs/#intersectionWith
[intersection]: http://ramdajs.com/0.19.0/docs/#intersection
[invoker]: http://ramdajs.com/0.19.0/docs/#invoker
[isEmpty]: http://ramdajs.com/0.19.0/docs/#isEmpty
[juxt]: http://ramdajs.com/0.19.0/docs/#juxt
[keysIn]: http://ramdajs.com/0.19.0/docs/#keysIn
[keys]: http://ramdajs.com/0.19.0/docs/#keys
[lastIndexOf]: http://ramdajs.com/0.19.0/docs/#lastIndexOf
[last]: http://ramdajs.com/0.19.0/docs/#last
[length]: http://ramdajs.com/0.19.0/docs/#length
[lensPath]: http://ramdajs.com/0.19.0/docs/#lensPath
[lensPath]: http://ramdajs.com/0.19.0/docs/#lensPath
[lensProp]: http://ramdajs.com/0.19.0/docs/#lensProp
[lens]: http://ramdajs.com/0.19.0/docs/#lens
[liftN]: http://ramdajs.com/0.19.0/docs/#liftN
[lift]: http://ramdajs.com/0.19.0/docs/#lift
[lt]: http://ramdajs.com/0.19.0/docs/#lt
[lte]: http://ramdajs.com/0.19.0/docs/#lte
[mapObjIndexed]: http://ramdajs.com/0.19.0/docs/#mapObjIndexed
[map]: http://ramdajs.com/0.19.0/docs/#map
[mathMod]: http://ramdajs.com/0.19.0/docs/#mathMod
[maxBy]: http://ramdajs.com/0.19.0/docs/#maxBy
[max]: http://ramdajs.com/0.19.0/docs/#max
[mean]: http://ramdajs.com/0.19.0/docs/#mean
[median]: http://ramdajs.com/0.19.0/docs/#median
[memoize]: http://ramdajs.com/0.19.0/docs/#memoize
[mergeAll]: http://ramdajs.com/0.19.0/docs/#mergeAll
[mergeWith]: http://ramdajs.com/0.19.0/docs/#mergeWith
[merge]: http://ramdajs.com/0.19.0/docs/#merge
[minBy]: http://ramdajs.com/0.19.0/docs/#minBy
[min]: http://ramdajs.com/0.19.0/docs/#min
[modulo]: http://ramdajs.com/0.19.0/docs/#modulo
[multiply]: http://ramdajs.com/0.19.0/docs/#multiply
[nAry]: http://ramdajs.com/0.19.0/docs/#nAry
[negate]: http://ramdajs.com/0.19.0/docs/#negate
[none]: http://ramdajs.com/0.19.0/docs/#none
[not]: http://ramdajs.com/0.19.0/docs/#not
[nth]: http://ramdajs.com/0.19.0/docs/#nth
[objOf]: http://ramdajs.com/0.19.0/docs/#objOf
[omit]: http://ramdajs.com/0.19.0/docs/#omit
[once]: http://ramdajs.com/0.19.0/docs/#once
[or]: http://ramdajs.com/0.19.0/docs/#or
[partialRight]: http://ramdajs.com/0.19.0/docs/#partialRight
[partial]: http://ramdajs.com/0.19.0/docs/#partial
[pathEq]: http://ramdajs.com/0.19.0/docs/#pathEq
[pathOr]: http://ramdajs.com/0.19.0/docs/#pathOr
[pathSatisfies]: http://ramdajs.com/0.19.0/docs/#pathSatisfies
[path]: http://ramdajs.com/0.19.0/docs/#path
[pickAll]: http://ramdajs.com/0.19.0/docs/#pickAll
[pickBy]: http://ramdajs.com/0.19.0/docs/#pickBy
[pick]: http://ramdajs.com/0.19.0/docs/#pick
[pipeP]: http://ramdajs.com/0.19.0/docs/#pipeP
[pipe]: http://ramdajs.com/0.19.0/docs/#pipe
[pluck]: http://ramdajs.com/0.19.0/docs/#pluck
[prepend]: http://ramdajs.com/0.19.0/docs/#prepend
[product]: http://ramdajs.com/0.19.0/docs/#product
[propEq]: http://ramdajs.com/0.19.0/docs/#propEq
[propOr]: http://ramdajs.com/0.19.0/docs/#propOr
[propSatisfies]: http://ramdajs.com/0.19.0/docs/#propSatisfies
[prop]: http://ramdajs.com/0.19.0/docs/#prop
[props]: http://ramdajs.com/0.19.0/docs/#props
[range]: http://ramdajs.com/0.19.0/docs/#range
[reduceRight]: http://ramdajs.com/0.19.0/docs/#reduceRight
[reduce]: http://ramdajs.com/0.19.0/docs/#reduce
[reject]: http://ramdajs.com/0.19.0/docs/#reject
[reverse]: http://ramdajs.com/0.19.0/docs/#reverse
[scan]: http://ramdajs.com/0.19.0/docs/#scan
[slice]: http://ramdajs.com/0.19.0/docs/#slice
[sortBy]: http://ramdajs.com/0.19.0/docs/#sortBy
[sort]: http://ramdajs.com/0.19.0/docs/#sort
[splitAt]: http://ramdajs.com/0.19.0/docs/#splitAt
[splitBy]: http://ramdajs.com/0.19.0/docs/#splitBy
[splitEvery]: http://ramdajs.com/0.19.0/docs/#splitEvery
[subtract]: http://ramdajs.com/0.19.0/docs/#subtract
[sum]: http://ramdajs.com/0.19.0/docs/#sum
[takeLastWhile]: http://ramdajs.com/0.19.0/docs/#takeLastWhile
[takeLast]: http://ramdajs.com/0.19.0/docs/#takeLast
[takeWhile]: http://ramdajs.com/0.19.0/docs/#takeWhile
[take]: http://ramdajs.com/0.19.0/docs/#take
[tap]: http://ramdajs.com/0.19.0/docs/#tap
[toPairsIn]: http://ramdajs.com/0.19.0/docs/#toPairsIn
[toPairs]: http://ramdajs.com/0.19.0/docs/#toPairs
[unapply]: http://ramdajs.com/0.19.0/docs/#unapply
[unary]: http://ramdajs.com/0.19.0/docs/#unary
[uncurry]: http://ramdajs.com/0.19.0/docs/#uncurry
[unionWith]: http://ramdajs.com/0.19.0/docs/#unionWith
[union]: http://ramdajs.com/0.19.0/docs/#union
[uniqWith]: http://ramdajs.com/0.19.0/docs/#uniqWith
[uniq]: http://ramdajs.com/0.19.0/docs/#uniq
[unless]: http://ramdajs.com/0.19.0/docs/#unless
[update]: http://ramdajs.com/0.19.0/docs/#update
[useWith]: http://ramdajs.com/0.19.0/docs/#useWith
[valuesIn]: http://ramdajs.com/0.19.0/docs/#valuesIn
[values]: http://ramdajs.com/0.19.0/docs/#values
[whereEq]: http://ramdajs.com/0.19.0/docs/#whereEq
[when]: http://ramdajs.com/0.19.0/docs/#when
[where]: http://ramdajs.com/0.19.0/docs/#where
[without]: http://ramdajs.com/0.19.0/docs/#without
[zipObj]: http://ramdajs.com/0.19.0/docs/#zipObj
[zipWith]: http://ramdajs.com/0.19.0/docs/#zipWith
[zip]: http://ramdajs.com/0.19.0/docs/#zip