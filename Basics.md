## Set-Up
Simply 'Drag-n-Drop' the `SCDefault` prefab into a scene.

//INSERT DRAG AND DROP GIF

- **`SCDefault` prefab path**: *Assets/SimpleCommands/Assets/SCDefault.prefab*

## Input
The command console supports both `legacy` and the `new input system`. It uses `Pre-processors` to detect which input is being used by open Unity project. As well as using keyboard input, several buttons have been provided in the default console UI implementation.

### Inputs as follows:

* Open Console: `¬`
* Close Console: `¬`
* Submit Input: `Enter`
* Cycle Previous Input: `Down Arrow` / `Up Arrow`

The inputs logic can be changed, more on this in [Creating Custom Functionality](https://github.com/KMiseckas/SimpleCommands-Community/wiki/Creating-Custom-Functionality) section.

## Command Suggestion & Detail Panel
A suggestion panel is displayed during command input. It displays the closest matching commands to the one being input.

//INSERT SUGGESTION AUTO-FIND FUNCTIONALITY GIF.

Suggestions can be clicked on to instantly fill the input field with the command name.

//INSERT CLICK AND FILL FROM SUGGESTION BOX GIF.

The suggestion box also displays some useful information such as the number of arguments, their types, and whether the command is of a `static` or `non-static` nature. More in [Commands](https://github.com/KMiseckas/SimpleCommands-Community/wiki/Commands) section.  

//INSERT IMAGE WITH HIGHLIGHTED [TARGET] EXAMPLE.

## Print Console Log
Another base feature is the ability to print the console to a `.txt` file. Use the `print` button or command `sc_print`.  

//INSERT IMAGE OF FILE.TXT
  
> **Note**: Clearing the console does not clear the full history, this means the log file will still contain all the cleared text.
