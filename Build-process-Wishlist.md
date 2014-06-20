The build:

* *Customizable.* A user should be able to pick and choose the components they want to include and build it that way. This means `ramda` should be componentized with dependencies between components described.

* *Include/exclude components.* Related to the above, we need a way to specify what components/modules/extensions to include in or exclude from the build. To do this we have to specify what is the "core" of `ramda`. Alson, note that inclusion may mean adding/overriding properties on the base `ramda` object. e.g., IO monad would add a `runIO` function to `ramda`.

* *Manage dependencies.* Customization may result in some functions depending on other functions. The build should transparently handle pulling required material. This may mean that "excluded" material winds up in the build anyways, if it is required.

* *Default builds/distributions.* We may want to define some common custom builds, e.g. "all", "with types", "with lazylists", or "no math", "no query", etc.

