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
- When typing out a command for types such as Vector2, brackets are optional: **(10,12,2)** or **10,12,2** will work.
- Any argument can be surrounded in quotation marks `(“)` or apostrophes `(‘)` to denote that anything within them should be counted as a single value. Originally meant only for text input, but left in so it works with any type of argument input.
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
