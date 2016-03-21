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
| | I want to remove the first value | [init]
| | I want to remove specific values | [without]
| | I want to remove values based on custom logic | [reject]
| | I want to remove all duplicates | [uniq]
| | I want to remove all duplicates based on custom logic | [uniqWith]
| | I want to remove values from the start | [drop]
| | I want to remove values from the start based on custom logic | [dropWhile]
| | I want to remove values from the end | [dropLast]
| | I want to remove values from the end based on custom logic | [dropLastWhile]
| | I want to compute the sum | [sum]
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
| | I want to split based on custom logic | [splitBy]
| | I want to split into chunks of a specific length |  [splitEvery]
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
| | I want to select a specific key | [prop] / [path]
| | I want to select a specific key and return a default if it is not found | [propOr] / [pathOr]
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
| relation | I want to compare for value equality | [equals]
| | I want to compare for reference equality | [identical]
| | I want to know if a value is less than another | [lt]
| | I want to know if a value is less than or equal to another | [lte]
| | I want to know if a value is greater than another | [gt]
| | I want to know if a value is greater than or equal to another | [gte]
| | I want to find the smallest of two values | [min]
| | I want to find the smallest of two values based on custom logic | [minBy]
| | I want to find the largest of two values | [max]
| | I want to find the largest of two values based on custom logic | [maxBy]

[map]: http://ramdajs.com/0.19.0/docs/#map
[addIndex]: http://ramdajs.com/0.19.0/docs/#addIndex
[pluck]: http://ramdajs.com/0.19.0/docs/#pluck
[filter]: http://ramdajs.com/0.19.0/docs/#filter
[slice]: http://ramdajs.com/0.19.0/docs/#slice
[take]: http://ramdajs.com/0.19.0/docs/#take
[takeWhile]: http://ramdajs.com/0.19.0/docs/#takeWhile
[takeLast]: http://ramdajs.com/0.19.0/docs/#takeLast
[takeLastWhile]: http://ramdajs.com/0.19.0/docs/#takeLastWhile
[init]: http://ramdajs.com/0.19.0/docs/#init
[without]: http://ramdajs.com/0.19.0/docs/#without
[reject]: http://ramdajs.com/0.19.0/docs/#reject
[uniq]: http://ramdajs.com/0.19.0/docs/#uniq
[uniqWith]: http://ramdajs.com/0.19.0/docs/#uniqWith
[drop]: http://ramdajs.com/0.19.0/docs/#drop
[dropWhile]: http://ramdajs.com/0.19.0/docs/#dropWhile
[dropLast]: http://ramdajs.com/0.19.0/docs/#dropLast
[dropLastWhile]: http://ramdajs.com/0.19.0/docs/#dropLastWhile
[sum]: http://ramdajs.com/0.19.0/docs/#sum
[mean]: http://ramdajs.com/0.19.0/docs/#mean
[median]: http://ramdajs.com/0.19.0/docs/#median
[reduce]: http://ramdajs.com/0.19.0/docs/#reduce
[reduceRight]: http://ramdajs.com/0.19.0/docs/#reduceRight
[scan]: http://ramdajs.com/0.19.0/docs/#scan
[head]: http://ramdajs.com/0.19.0/docs/#head
[last]: http://ramdajs.com/0.19.0/docs/#last
[nth]: http://ramdajs.com/0.19.0/docs/#nth
[find]: http://ramdajs.com/0.19.0/docs/#find
[findLast]: http://ramdajs.com/0.19.0/docs/#findLast
[indexOf]: http://ramdajs.com/0.19.0/docs/#indexOf
[findIndex]: http://ramdajs.com/0.19.0/docs/#findIndex
[lastIndexOf]: http://ramdajs.com/0.19.0/docs/#lastIndexOf
[findLastIndex]: http://ramdajs.com/0.19.0/docs/#findLastIndex
[all]: http://ramdajs.com/0.19.0/docs/#all
[any]: http://ramdajs.com/0.19.0/docs/#any
[none]: http://ramdajs.com/0.19.0/docs/#none
[allUniq]: http://ramdajs.com/0.19.0/docs/#allUniq
[update]: http://ramdajs.com/0.19.0/docs/#update
[lensPath]: http://ramdajs.com/0.19.0/docs/#lensPath
[adjust]: http://ramdajs.com/0.19.0/docs/#adjust
[prepend]: http://ramdajs.com/0.19.0/docs/#prepend
[append]: http://ramdajs.com/0.19.0/docs/#append
[insert]: http://ramdajs.com/0.19.0/docs/#insert
[insertAll]: http://ramdajs.com/0.19.0/docs/#insertAll
[groupBy]: http://ramdajs.com/0.19.0/docs/#groupBy
[length]: http://ramdajs.com/0.19.0/docs/#length
[range]: http://ramdajs.com/0.19.0/docs/#range
[splitAt]: http://ramdajs.com/0.19.0/docs/#splitAt
[splitBy]: http://ramdajs.com/0.19.0/docs/#splitBy
[splitEvery]: http://ramdajs.com/0.19.0/docs/#splitEvery
[sort]: http://ramdajs.com/0.19.0/docs/#sort
[sortBy]: http://ramdajs.com/0.19.0/docs/#sortBy
[concat]: http://ramdajs.com/0.19.0/docs/#concat
[intersection]: http://ramdajs.com/0.19.0/docs/#intersection
[intersectionWith]: http://ramdajs.com/0.19.0/docs/#intersectionWith
[difference]: http://ramdajs.com/0.19.0/docs/#difference
[differenceWith]: http://ramdajs.com/0.19.0/docs/#differenceWith
[union]: http://ramdajs.com/0.19.0/docs/#union
[unionWith]: http://ramdajs.com/0.19.0/docs/#unionWith
[zip]: http://ramdajs.com/0.19.0/docs/#zip
[zipWith]: http://ramdajs.com/0.19.0/docs/#zipWith
[mapObjIndexed]: http://ramdajs.com/0.19.0/docs/#mapObjIndexed
[prop]: http://ramdajs.com/0.19.0/docs/#prop
[path]: http://ramdajs.com/0.19.0/docs/#path
[propOr]: http://ramdajs.com/0.19.0/docs/#propOr
[pathOr]: http://ramdajs.com/0.19.0/docs/#pathOr
[pick]: http://ramdajs.com/0.19.0/docs/#pick
[pickAll]: http://ramdajs.com/0.19.0/docs/#pickAll
[pickBy]: http://ramdajs.com/0.19.0/docs/#pickBy
[dissoc]: http://ramdajs.com/0.19.0/docs/#dissoc
[dissocPath]: http://ramdajs.com/0.19.0/docs/#dissocPath
[omit]: http://ramdajs.com/0.19.0/docs/#omit
[assoc]: http://ramdajs.com/0.19.0/docs/#assoc
[assocPath]: http://ramdajs.com/0.19.0/docs/#assocPath
[lens]: http://ramdajs.com/0.19.0/docs/#lens
[lensProp]: http://ramdajs.com/0.19.0/docs/#lensProp
[lensPath]: http://ramdajs.com/0.19.0/docs/#lensPath
[evolve]: http://ramdajs.com/0.19.0/docs/#evolve
[has]: http://ramdajs.com/0.19.0/docs/#has
[hasIn]: http://ramdajs.com/0.19.0/docs/#hasIn
[propEq]: http://ramdajs.com/0.19.0/docs/#propEq
[pathEq]: http://ramdajs.com/0.19.0/docs/#pathEq
[propSatisfies]: http://ramdajs.com/0.19.0/docs/#propSatisfies
[pathSatisfies]: http://ramdajs.com/0.19.0/docs/#pathSatisfies
[whereEq]: http://ramdajs.com/0.19.0/docs/#whereEq
[where]: http://ramdajs.com/0.19.0/docs/#where
[keys]: http://ramdajs.com/0.19.0/docs/#keys
[keysIn]: http://ramdajs.com/0.19.0/docs/#keysIn
[values]: http://ramdajs.com/0.19.0/docs/#values
[valuesIn]: http://ramdajs.com/0.19.0/docs/#valuesIn
[toPairs]: http://ramdajs.com/0.19.0/docs/#toPairs
[toPairsIn]: http://ramdajs.com/0.19.0/docs/#toPairsIn
[eqProps]: http://ramdajs.com/0.19.0/docs/#eqProps
[objOf]: http://ramdajs.com/0.19.0/docs/#objOf
[zipObj]: http://ramdajs.com/0.19.0/docs/#zipObj
[clone]: http://ramdajs.com/0.19.0/docs/#clone
[merge]: http://ramdajs.com/0.19.0/docs/#merge
[mergeWith]: http://ramdajs.com/0.19.0/docs/#mergeWith
[mergeAll]: http://ramdajs.com/0.19.0/docs/#mergeAll
[compose]: http://ramdajs.com/0.19.0/docs/#compose
[pipe]: http://ramdajs.com/0.19.0/docs/#pipe
[composeP]: http://ramdajs.com/0.19.0/docs/#composeP
[pipeP]: http://ramdajs.com/0.19.0/docs/#pipeP
[curry]: http://ramdajs.com/0.19.0/docs/#curry
[partial]: http://ramdajs.com/0.19.0/docs/#partial
[partialRight]: http://ramdajs.com/0.19.0/docs/#partialRight
[uncurry]: http://ramdajs.com/0.19.0/docs/#uncurry
[flip]: http://ramdajs.com/0.19.0/docs/#flip
[apply]: http://ramdajs.com/0.19.0/docs/#apply
[converge]: http://ramdajs.com/0.19.0/docs/#converge
[useWith]: http://ramdajs.com/0.19.0/docs/#useWith
[juxt]: http://ramdajs.com/0.19.0/docs/#juxt
[unapply]: http://ramdajs.com/0.19.0/docs/#unapply
[unary]: http://ramdajs.com/0.19.0/docs/#unary
[binary]: http://ramdajs.com/0.19.0/docs/#binary
[nAry]: http://ramdajs.com/0.19.0/docs/#nAry
[identity]: http://ramdajs.com/0.19.0/docs/#identity
[invoker]: http://ramdajs.com/0.19.0/docs/#invoker
[once]: http://ramdajs.com/0.19.0/docs/#once
[tap]: http://ramdajs.com/0.19.0/docs/#tap
[bind]: http://ramdajs.com/0.19.0/docs/#bind
[lift]: http://ramdajs.com/0.19.0/docs/#lift
[liftN]: http://ramdajs.com/0.19.0/docs/#liftN
[memoize]: http://ramdajs.com/0.19.0/docs/#memoize
[equals]: http://ramdajs.com/0.19.0/docs/#equals
[identical]: http://ramdajs.com/0.19.0/docs/#identical
[lt]: http://ramdajs.com/0.19.0/docs/#lt
[lte]: http://ramdajs.com/0.19.0/docs/#lte
[gt]: http://ramdajs.com/0.19.0/docs/#gt
[gte]: http://ramdajs.com/0.19.0/docs/#gte
[min]: http://ramdajs.com/0.19.0/docs/#min
[minBy]: http://ramdajs.com/0.19.0/docs/#minBy
[max]: http://ramdajs.com/0.19.0/docs/#max
[maxBy]: http://ramdajs.com/0.19.0/docs/#maxBy