## Set-Up
Simply 'Drag-n-Drop' the `SCDefault` prefab into a scene.
Create an `EventSystem` game object within your scene.


An event system is required because the default implementation of the `SimpleCommands` uses the `Unity` UI to create and interact with the console.

> Note: The `EventSystem` must exist on any scene where the console will be used.

![Drag n Drop Gif](https://github.com/KMiseckas/SimpleCommands-Community/blob/main/docs/gifs/Drag_N_Drop.gif)

![EventSystem](https://github.com/KMiseckas/SimpleCommands-Community/blob/main/docs/gifs/EventSystem.gif)  

- **`SCDefault` prefab path**: *Assets/SimpleCommands/Assets/SCDefault.prefab*

## Input
The command console supports both `legacy` and the `new input system`. It uses `Pre-processors` to detect which input is being used by the currently open Unity project. Keyboard and button input has also been provided in the default console UI implementation.

### Inputs as follows:

* Open Console: `¬` + `left ctrl`
* Close Console: `¬` + `left ctrl`
* Submit Input: `Enter`
* Cycle Previous Input: `Down Arrow` / `Up Arrow`

The input logic can be changed. For legacy input system this can be done by overriding `SCBase` methods: 
* `ToggleInputLegacy()`
* `IssueCommandInputLegacy()`
* `PreviousCommandInputLegacy()`
* `NextCommandInputLegacy()`  
  
or if using the new input system, then simply by providing a different input action map to the `PlayerInput` component on `SCDefault` object.

## Command Suggestion & Detail Panel
A suggestion panel is displayed during command input. It displays the closest matching commands to the one being input.

Suggestions can be clicked on to instantly fill the input field with the command name.

![Detail Panel Gif](https://github.com/KMiseckas/SimpleCommands-Community/blob/main/docs/gifs/Detail_box.gif)

The suggestion box also displays some useful information such as the number of arguments, their types, and whether the command is of a `static` or `non-static` nature. More in [Commands](https://github.com/KMiseckas/SimpleCommands-Community/wiki/Commands) section.  

## Print Console Log
Another base feature is the ability to print the console to a `.txt` file. Use the `print` button or command `sc_print`.  
  
> **Note**: Clearing the console does not clear the full history, this means the log file will still contain all the cleared text.
