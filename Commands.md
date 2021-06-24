### Command Input
Entering a command is as simple as typing out the command key and its arguments.

**Try input and submit the following command**:  _sc_command_list_

> **Note**: The system automatically converts everything to lowercase, so it does not matter whether the command is entered upper or lowercase.

### Command Arguments
The suggestion box can be used to determine what the arguments and their types are, as seen in the example below:  
  
> **Note**: More details can be requested about a command by using the command `sc_command_help <string: commandName>`. This will output more information (if applicable) to the console window.  

- Arguments are displayed in the following format within the suggestion panel: \<int32>, \<Vector3>, Type, and etc.
- When typing out a command, the angle brackets must be ignored (\< & \>).
- When typing out a command for types such as Vector2, brackets are optional: **(10,12,2)** or **10,12,2** will work.
- More on supported types in the [**Default Type Parsers**](https://github.com/KMiseckas/SimpleCommands-Community/wiki/Default-Type-Parsers) section.

> **Note**: Different types will take different formats for arguments when inputting commands. This is because each type contains its own unique parser, which the user may also define or re-define existing ones, more in [Custom Type Parsing](https://github.com/KMiseckas/SimpleCommands-Community/wiki/Custom-Type-Parsing).

**Example Arguments**: commandKey \<int32> \<Vector2> \<float>(opt)  
**Example Input**: commandKey 20 (2,3)
  
Note: The _(opt)_ notation means the argument is optional.

### Command Targets
Some commands can only be invoked on `Targets`, in other words, they only invoke on instances.  

The project defines some default instances that can be used as `Target`, more on this in the [Default Target Parsers]() section.  
  
If a command suggestion box contains the notation `[Target]` that means the command can only be executed on instances. If the [Target] argument is left empty, the command will try to invoke every possible scene object that contains that method. 

Note: Depending on object count in a scene, this command may be slow, it is recommended targets are given as arguments so the correct objects are targeted when invoking a command.

Target argument has to be filled out within square brackets `[...]`.
Target argument must have a `key` and a `value`, where the `key` describes the type of target and the `value` the target identifier, `[tag=example_tag]`
An `=` sign must be used between the `key` and the `value`.  

More target parsers can be added by the user, this is covered in the [Custom Target Parsing](https://github.com/KMiseckas/SimpleCommands-Community/wiki/Custom-Target-Parsing) section.


Defining Commands
Commands are very simple to define using the `[SCCommand]` attribute.

The `[SCCommand]` attribute has three optional arguments:
commandKey: Gives the command a custom name, if not provided, the system tries to use the methods name.
commandDesc: Gives the command a custom description, if not provided, no description will exist.
buildTarget: Tells the command when it can be enabled using `Pre-Processors`.

Three different build targets exist:
DEVELOPMENT_ONLY:  Command should only be usable for development builds.
PRODUCTION_ONLY: Command should only be usable for production/delivery builds.
PRODUCTION_AND_DEVELOPMENT:  Command should be usable both within development and production builds.

Commands can have aliases by adding several of the same attribute but using different `commandKey` values.

Example:
```C#
[SCCommand]
private static void CommandMethodOne(int x, int y = 2){}

[SCCommand(commandKey: “CustomKey”, commandDesc: “Custom Description”, buildTarget: BuildTarget.DEVELOPMENT_ONLY)]
public void CommandMethodTwo(int x){}
```

Note: Command keys must be unique, so if a `SCCommand` attribute is used on an overloaded method, the system will throw an exception if a custom command key has not been provided.

Note: Commands are not inherited.


> **Note**: Commands that are executed on `Non-Static` methods can only be invoked onto monobehaviours, however, this behaviour can be added by the user as an extension of the default system.