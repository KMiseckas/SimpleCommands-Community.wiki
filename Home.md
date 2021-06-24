A quick drag-n-drop solution for creating an in-game command console, easy command definitions and extensible features within Unity. 

Designed for simplicity, no clutter, no mess.

Unity Asset Store: [SimpleCommands](https://github.com/KMiseckas/SimpleCommands-Community/wiki)

Bug, query or requesting a feature? Raise an [Issue](https://github.com/KMiseckas/SimpleCommands-Community/issues).

Please use the [Quick Guide](https://github.com/KMiseckas/SimpleCommands-Community/wiki/Quick-Guide) to get started with the asset. 

Features:
Easy set-up with a drag-n-drop prefab, works out of the box.
Performance in mind, stores all commands and method details on game initialization.
Command definitions using [SCComand] attribute.
Command execution on static and non-static functions.
Extensible list of `Type` parsers for command arguments.
Extensible list of `Target` parsers for command invoke target argument.
Command suggestion panel.
Support for Legacy & New input system.
Support methods with any amount of parameters (including optional parameters).

Note: Console UI has been designed to fit a landscape screen. The default console UI does not take mobile devices into consideration. This however can be reimplemented or adjusted by the user by creating a custom UI.

Note: Commands that are executed on `Non-Static` methods can only be invoked onto monobehaviours, however, this behaviour can be added by the user as an extension of the default system.

This asset contains two main name spaces. The `Base` and `Implementations`.
`SimpleCommands.Runtime.Base.*`
`SimpleCommands.Runtime.Implemenations.*`

The asset is split into the above name spaces to separate the core logic from the implemented (extensible / changeable) logic. The classes within the implemented namespace can be considered as default components that are responsible for executing different jobs once the `core` class requests it. These classes can be extended to amend or add onto their logic as well as be completely replaced with user defined behaviour by implementing the corresponding interfaces.

More on customization in the [Customization](https://github.com/KMiseckas/SimpleCommands-Community/wiki/Customization) section and current implementation in the [Default Implementation](https://github.com/KMiseckas/SimpleCommands-Community/wiki/Default-Implementation) section.  
