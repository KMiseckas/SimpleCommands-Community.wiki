## NameSpace

This asset contains two main name spaces. The `Base` and `Implementations`.
- `SimpleCommands.Runtime.Base.*`
- `SimpleCommands.Runtime.Implemenations.*`

//INSERT SIMPLE PROJECT SPLIT (CLASS DIAGRAM) HERE.

The project is split into the above namespaces to separate the core logic from the implemented (extensible) logic. The classes within the implemented namespace can be considered as default components that are responsible for executing different jobs upon the request of the core `SCBase` class. These classes can be extended to add to their logic as well as be completely replaced with user-defined behavior by implementing the corresponding interfaces and extending the `SCBase` class.

More on customization in the [Customization](https://github.com/KMiseckas/SimpleCommands-Community/wiki/Customization) section and default implementations in the [Default Implementation](https://github.com/KMiseckas/SimpleCommands-Community/wiki/Default-Implementation) section.  