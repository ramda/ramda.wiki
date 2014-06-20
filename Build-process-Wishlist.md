Customization
-------------

* *Customizable.* A user should be able to pick and choose the components they want to include and build it that way. This means `ramda` should be componentized with dependencies between components described.

* *Include/exclude components.* Related to the above, we need a way to specify what components/modules/extensions to include in or exclude from the build. To do this we have to specify what is the "core" of `ramda`. Alson, note that inclusion may mean adding/overriding properties on the base `ramda` object. e.g., IO monad would add a `runIO` function to `ramda`.

* *Manage dependencies.* Customization may result in some functions depending on other functions. The build should transparently handle pulling required material. This may mean that "excluded" material winds up in the build anyways, if it is required.

* *Default builds/distributions.* We may want to define some common custom builds, e.g. "all", "with types", "with lazylists", or "no math", "no query", etc.


Modularization
--------------

In support of the goals of customization, it might be best if we complete the proof of concept started in the `modularization` branch.  If we separate the functions into their own files in folders that represented high-level component groups (e.g. 'math'), and if each file `requires` its own dependencies, then we should easily be able to create each of these custom builds from an initial list of what components are required.


Documentation
-------------

The initial documentation in the wiki is great, but it would be nice to be able to generate various output formats from a common input.  If we do modularize into, say, `core/compose.js`, perhaps the compose documentation could be stored in `core/compose.md` and we can then create an overall documentation from there.  (We could even then build documentation for the separate default builds if desired.)

Functions must be documented with their signatures, (e.g `prop :: String -> Obj -> &alpha;`) as that is the most pertinent info when composing them.