# Types (WIP)

## `Apply`
`Apply` is a typeclass which extends `Functor`. A type implements `Apply` if it implements `Functor` and an `ap` function.

```
Apply f => f (a → b) → f a → f b
```

## TODO:

`Ord b => (a → b) → a → a → Number`
`Chain m => (a → m b) → m a → m b,`
`Filterable f => (a → Boolean) → f a → f a`
`Lens s a = Functor f => (a → f a) → s → f s`
`Ord a => a → a → Boolean`
`Functor f => (a → b) → f a → f b`
`(Applicative f, Traversable t) => (a → f a) → t (f a) → f (t a)`