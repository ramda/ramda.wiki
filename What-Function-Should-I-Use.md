Ramda has nearly 200 functions so it can sometimes be difficult to know what to use and when. This is a non-exhaustive list of common actions you may wish to perform and the functions that are most likely to be suited to the task.

| Type | Action | Function
| --- | --- | --- |
| List | change every value | [map]
| | receive the index of each element along with the value when iterating over a list | [addIndex]
| | pull a property off each value | [pluck]
| | select values based on custom logic | [filter]
| | select values from a specific index range | [slice]
| | select values from the start | [take]
| | select values from the start based on custom logic | [takeWhile]
| | select values from the end | [takeLast]
| | select values from the end based on custom logic | [takeLastWhile]
| | remove the last value | [init]
| | remove specific values | [without]
| | remove values based on custom logic | [reject]
| | dedupe, remove all duplicates | [uniq]
| | dedupe, remove all duplicates based on custom logic | [uniqWith]
| | remove values based on index | [remove]
| | remove values from the start | [drop]
| | remove values from the start based on custom logic | [dropWhile]
| | remove values from the end | [dropLast]
| | remove values from the end based on custom logic | [dropLastWhile]
| | compute the sum | [sum]
| | compute the product | [product]
| | compute the average | [mean]
| | compute the median | [median]
| | compute based on custom logic and only output the final value | [reduce] / [reduceRight]
| | compute based on custom logic and output the values as they are calculated | [scan]
| | take the first value | [head]
| | take the last value | [last]
| | take a value from a specific index | [nth]
| | take the first occurrence of a value based on custom logic | [find]
| | take the last occurrence of a value based on custom logic | [findLast]
| | know if a specific value is present | [includes]
| | know where the first occurrence of a value is | [indexOf]
| | know where the first occurrence of a value is based on custom logic | [findIndex]
| | know where the last occurrence of a value is | [lastIndexOf]
| | know where the last occurrence of a value is based on custom logic | [findLastIndex]
| | know if a condition is satisfied by all of the values | [all]
| | know if a condition is satisfied by any of the values | [any]
| | know if a condition is satisfied by none of the values | [none]
| | replace a value at a specific index | [update]
| | replace a value at a specific index based on custom logic | [adjust] / [lensPath]
| | add a value at the start | [prepend]
| | add a value at the end | [append]
| | add a value at a specific index | [insert]
| | add multiple values at a specific index | [insertAll]
| | group values based on custom logic | [groupBy]
| | know how many values it contains | [length]
| | get a specific range of integer values | [range]
| | split at a specific index | [splitAt]
| | split based on custom logic | [splitWhen](http://ramdajs.com/0.23.0/docs/#splitWhen)
| | split into chunks of a specific length |  [splitEvery]
| | reverse | [reverse]
| | sort | [sort]
| | sort based on custom logic | [sortBy]
| | concatenate two lists | [concat]
| | find the common values in two lists | [intersection]
| | find the common values in two lists based on custom logic | [intersectionWith]
| | find the distinct values compared to another list | [difference]
| | find the distinct values compared to another list based on custom logic | [differenceWith]
| | combine two lists into a list of unique values | [union]
| | combine two lists into a list of unique values based on custom logic | [unionWith]
| | combine two lists into a list of pairs | [zip]
| | combine two lists into a list of pairs based on custom logic | [zipWith]
| | convert list of objects into one object | [indexBy]
| | split a list into two sub lists based on a single predicate function | [partition]
|Object| change every value | [map] / [mapObjIndexed]
| | select a specific key's value | [prop] / [path]
| | select a specific key's value or return a default if it is not found | [propOr] / [pathOr]
| | select specific keys' values | [props]
| | select specific keys | [pick] / [pickAll]
| | select keys based on custom logic | [filter] / [pickBy]
| | remove a specific key | [dissoc] / [dissocPath]
| | remove specific keys | [omit]
| | remove specific keys based on custom logic | [reject]
| | add a specific key and value | [assoc] / [assocPath]
| | replace a specific value based on custom logic | [lens] / [lensProp] / [lensPath]
| | replace specific values based on custom logic | [evolve]
| | know if a specific key is present | [has] / [hasIn]
| | know if a specific key has a specific value | [propEq] / [pathEq]
| | know if a specific key's value satisfies a custom predicate | [propSatisfies] / [pathSatisfies]
| | know if specific keys have specific values | [whereEq]
| | know if specific keys' values satisfy custom predicates | [where]
| | list all the keys | [keys] / [keysIn]
| | list all the values | [values] / [valuesIn]
| | convert to a list of pairs | [toPairs] / [toPairsIn]
| | know if two objects share the same key and value | [eqProps]
| | create an object with a single key and value | [objOf]
| | create an object with multiple keys and values | [zipObj]
| | clone an object | [clone]
| | transform an object | [applySpec]
| | merge two objects into one object | [merge]
| | merge two objects into one object based on custom duplicate key logic | [mergeWith]
| | merge more than two objects into one object | [mergeAll]
| Functions | combine functions | [compose] / [pipe]
| | combine promise returning functions | [composeP] / [pipeP]
| | curry a function | [curry]
| | partially apply a function | [partial] / [partialRight]
| | uncurry a function | [uncurry]
| | swap the argument order | [flip]
| | apply a list of arguments | [apply]
| | apply multiple functions to a single value and merge the results somehow | [converge]
| | transform a function's arguments | [useWith]
| | apply a list of functions to each argument and collect the results | [juxt]
| | create a variadic function from one that takes an array | [unapply]
| | restrict the number of accepted arguments to 1 | [unary]
| | restrict the number of accepted arguments to 2 | [binary]
| | restrict the number of accepted arguments to specific number | [nAry]
| | return the supplied argument unchanged | [identity]
| | turn a method into a function | [invoker]
| | invoke a function only once | [once]
| | inspect values without affecting them | [tap]
| | bind to a specific context | [bind]
| | lift a function | [lift] / [liftN]
| | memoize | [memoize]
| Logic | apply a function based on conditional logic | [ifElse] / [cond] / [unless] / [when]
| | negate a value | [not]
| | know if either of two values are truthy | [or]
| | know if two values are truthy | [and]
| | invert a predicate function | [complement]
| | know if a value satisfies at least one of two predicates | [either]
| | know if a value satisfies two predicates | [both]
| | know if a value satisfies at least one of a list of predicates | [anyPass]
| | know if a value satisfies at every one of a list of predicates | [allPass]
| | produce an empty value | [empty]
| | know if a value is empty | [isEmpty]
| Relation | compare for value equality | [equals]
| | compare for reference equality | [identical]
| | know if a value is less than another | [lt]
| | know if a value is less than or equal to another | [lte]
| | know if a value is greater than another | [gt]
| | know if a value is greater than or equal to another | [gte]
| | find the smallest of two values | [min]
| | find the smallest of two values based on custom logic | [minBy]
| | find the largest of two values | [max]
| | find the largest of two values based on custom logic | [maxBy]
| Maths | increment a number by one | [inc]
| | decrement a number by one | [dec]
| | add two numbers | [add]
| | subtract one number from another | [subtract]
| | multiply two numbers | [multiply]
| | divide one number by another | [divide]
| | negate a number | [negate]
| | divide one number by another and get the remainder | [modulo] / [mathMod]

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
[applySpec]: http://ramdajs.com/docs/#applySpec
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
[contains]: http://ramdajs.com/docs/#contains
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
[includes]: http://ramdajs.com/docs/#includes
[indexOf]: http://ramdajs.com/docs/#indexOf
[indexBy]: http://ramdajs.com/docs/#indexBy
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
[partition]: https://ramdajs.com/docs/#partition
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
[remove]: http://ramdajs.com/docs/#remove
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
