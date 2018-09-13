
## `Suki` module

### Exports

The suki module has two exports:

-  `suki`

    An instance of the `Suki` class. `Suki` class is intentionally not exported, as it's intentionally instantiated and exported to prevent confusion and duplication.

-  `SubSystem`

    A mixin class for extending Suki.js. You can use `SubSystem` to easily create a class the hooks into the event lifecycle of `suki.js`

### Event Lifecycle

⌚