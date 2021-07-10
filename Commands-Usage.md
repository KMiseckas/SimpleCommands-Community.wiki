## Command Input
Entering a command is as simple as typing out the command key and its arguments.

**Try input and submit the following command**:  _sc_command_list_

![Command Input GIF](https://github.com/KMiseckas/SimpleCommands-Community/blob/main/docs/gifs/Command%20Input%20GIF.gif)

> **Note**: The system automatically converts everything to lowercase, so it does not matter whether the command is entered upper or lowercase.

## Command Arguments
The suggestion box can be used to determine what the arguments and their types are, as seen in the example below:  
  
![Command Details Panel GIF](https://github.com/KMiseckas/SimpleCommands-Community/blob/main/docs/gifs/Detail_box.gif)

- Arguments are displayed in the following format within the suggestion panel: \<int32>, \<Vector3>, Type, and etc.
- When typing out a command, the angle brackets must be ignored (\< & \>).
- Any argument can be surrounded in either double quote, single quote, or back quote characters ( “, ' or ` ) to denote that anything within them should be counted as a single argument. Works with any type of argument and is also used for nested command arguments (See Below).
- More on supported types in the [**Default Type Parsers**](https://github.com/KMiseckas/SimpleCommands-Community/wiki/Default-Type-Parsers) section.

> **Note**: More details can be requested about a command by using the command `sc_command_help <string: commandName>`. This will output more information (if applicable) to the console window.  

> **Note**: Different types will take different formats for arguments when inputting commands. This is because each type contains its own unique parser, which the user can also define or override from existing ones, more in [Custom Type Parsing](https://github.com/KMiseckas/SimpleCommands-Community/wiki/Custom-Type-Parsing).

**Example Arguments**: commandKey \<int32> \<Vector2> \<string> \<float>(opt)
**Example Input**: commandKey 20 (2,3) “Well Hello There”
  
Note: The _(opt)_ notation means the argument is optional.

## Command Targets
Some commands can only be invoked on `Targets`, in other words, they only invoke on class instances.  

The project defines some default instances that can be used as `Target` arguments, more on this in the [Default Target Parsers](https://github.com/KMiseckas/SimpleCommands-Community/wiki/Default-Target-Parsers) section.  
  
If a command suggestion box contains the notation `[Target]` that means the command can only be executed on instances. If the `[Target]` argument is left null/empty during command submission, by default the command will try to invoke every possible monobehaviour object that contains that method. 

![Target Example](https://github.com/KMiseckas/SimpleCommands-Community/blob/main/docs/images/TargetExample.png)

> **Note**: Depending on object count in a scene, this command may be slow, it is recommended targets are given as arguments so the correct objects are targeted when invoking a command or better yet a custom implementation for a specific [Target] is created.

- Target argument has to be filled out within square brackets `[...]`.
- Target argument must have a `key` and a `value`, where the `key` describes the type of target and the `value` is the target identifier, `[tag=example_tag]`
- An `=` sign must be used between the `key` and the `value`.  

More target parsers can be added by the user, this is covered in the [Custom Target Parsing](https://github.com/KMiseckas/SimpleCommands-Community/wiki/Custom-Target-Parsing) section.

## Nested Commands
The asset supports 2 levels of nested assets. This means that commands can be inserted as arguments, and that nested command will be executed to return a value for the main command.  
  
For example, take a command that takes an `<int>` as an argument:  
* print_out_int <int32>
  
You may want to print out a value that another game object provides. With nested commands we can do this:  
* print_out_int '@get_object_id [name=Enemy_2]'

This will execute the command of `get_object_id` on an instance of GameObject that is named `Enemy_2`, this command will return an `int` type. The `print_out_int` command will then take this `int` and print out the result.  
  
We could go deeper and make the command messier by nesting more commands, for example:  
* print_out_int `@find_difference "@multiply 2 3" "@multiply 4 5"'  
  
In this example, we are going to print out a value that is the difference between 2 values. Command `find_difference` takes 2 ints which are provided from 2 other commands.  
  
Rules for writing nested commands:
* A nested command must be enclosed with either Single Quote, Back Quote or Double Quote. 
* A nested command that is nested within another nested command cannot contain the same enclosure character. If the parent nested command is using the `SingleQuote` then the nested command must be either `Back Quote` or `Double Quote`. This is the current limitation of the system.
* Before a command name is given, the symbol `@` must be used as seen in the examples above. This denotes that it is a command that is being requested for execution.
