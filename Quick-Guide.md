### Sub-Sections
The following sub-sections will outline the information required to make full use of the default implementations of `Simple Commands` console and commands.

- [**Basics**](https://github.com/KMiseckas/SimpleCommands-Community/wiki/Basics) : Outline how to get the console up and running as well as the input that controls the console.
- [**Commands**](https://github.com/KMiseckas/SimpleCommands-Community/wiki/Commands): Shows how to use and define commands.
- [**Type Parsers**](https://github.com/KMiseckas/SimpleCommands-Community/wiki/Default-Type-Parsers): List of default type parsers.

### NameSpace

This asset contains two main name spaces. The `Base` and `Implementations`.
- `SimpleCommands.Runtime.Base.*`
- `SimpleCommands.Runtime.Implemenations.*`

The project is split into the above namespaces to separate the core logic from the implemented (extensible) logic. The classes within the implemented namespace can be considered as default components that are responsible for executing different jobs upon the request of the core `SCBase` class. These classes can be extended to add to their logic as well as be completely replaced with user defined behaviour by implementing the corresponding interfaces and extending `SCBase` class.

More on customization in the [Customization](https://github.com/KMiseckas/SimpleCommands-Community/wiki/Customization) section and default implementations in the [Default Implementation](https://github.com/KMiseckas/SimpleCommands-Community/wiki/Default-Implementation) section.  