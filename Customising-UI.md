### Customization 
UI can be customized either with simple changes or a complete overhaul.  
  
The UI is not a core part of the `SimpleCommands` project but rather a default implementation that has been provided alongside the project. This UI is created using the Unity UI system and therefore contains all the customization features that Unity provides, for example, changing console colours, font, properties etc.

![Simple Customizing](https://github.com/KMiseckas/SimpleCommands-Community/blob/main/docs/gifs/Customizing%20UI%20Properties.gif)
 
### Creating Custom UI
As mentioned in the previous section, the UI is not a core system but is rather an implementation on top of several core abstract classes that the main `SimpleCommands` class requires in order for the system to work.  
  
The implementations of the following abstract classes are **required**:
- **BaseCommandOutputDisplay.cs**
- **BaseCommandInputDisplay.cs**
- **SuggestionDisplay.cs**

To create a Custom UI, the developer can use the technology they want as long as these classes contain an implementation.  
  
To add an implementation as one to use by the system, simply extend `SCBase` and drag-in/initialize the fields with the new implementations.

![Customize UI](https://github.com/KMiseckas/SimpleCommands-Community/blob/main/docs/images/Custom%20UI%20Implementation.png)

> Note that the abstract classes only contain the bare minimum that the `SimpleCommands` system requires, any additional features are up to the developer to implement. For example, things such as scrolling, effects, text colours, suggestion on-click events, and etc.