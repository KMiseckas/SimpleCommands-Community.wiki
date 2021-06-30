## Defining Commands
Commands are very simple to define using the `[SCCommand]` attribute.

![Command Definition](https://github.com/KMiseckas/SimpleCommands-Community/blob/main/docs/images/Command_Definition.png)

The `[SCCommand]` attribute has three optional arguments:
- **commandKey**: Gives the command a custom name, if not provided, the system tries to use the methods name.
- **commandDesc**: Gives the command a custom description, if not provided, no description will exist.
- **buildTarget**: Tells the command when it can be enabled using `Pre-Processors`.

Three different build targets exist:
- **DEVELOPMENT_ONLY**:  Command will only be usable on development builds.
- **PRODUCTION_ONLY**: Command will only be usable on production/delivery builds.
- **PRODUCTION_AND_DEVELOPMENT**:  Command will only be usable on both development and production builds.

![Command Build Target Argument](https://github.com/KMiseckas/SimpleCommands-Community/blob/main/docs/images/Command_definition_BuildTarget.png)

Commands can have aliases by adding several of the same attributes but using different `commandKey` values.

![Command Aliases](https://github.com/KMiseckas/SimpleCommands-Community/blob/main/docs/images/Command_Alias.png)

### Example:
```C#
[SCCommand] //Auto generates a command name of `commandmethodone`.
private static void CommandMethodOne(int x, int y = 2){}

[SCCommand(commandKey: “CustomKey”, commandDesc: “Custom Description”, buildTarget: BuildTarget.DEVELOPMENT_ONLY)]
public void CommandMethodTwo(int x){}
```

If an instance of an object that contains a command does not exit, the console will safely output an error message.

> Note: Command keys must be unique, so if a `SCCommand` attribute is used on an overloaded method, the system will throw an exception if a custom command key has not been provided.

> Note: Commands are not inherited.

> **Note**: Commands that are executed on `Non-Static` methods can only be invoked onto monobehaviours, however, this behaviour can be added by the user as an extension of the default system.