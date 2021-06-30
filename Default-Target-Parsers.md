### Default Targets Parsers
SimpleCommands project comes with several in-built targets that can be used as arguments for commands `[Target]` argument. These `Targets` are only usable on commands that are defined on non-static methods. More targets can be added by following the steps in [**Custom Target Parsing**](https://github.com/KMiseckas/SimpleCommands-Community/wiki/Custom-Target-Parsing).  
  
In summary, if a `SCCommand` attribute is added to a non-static method, then the command will contain an optional parameter of `[Target]`. The argument for that parameter can be entered anywhere within the command as long as the argument is covered in square brackets, for example: [t:tagName].

![Static command method](https://github.com/KMiseckas/SimpleCommands-Community/blob/main/docs/images/Example_Command_Method.png)  
![Target command](https://github.com/KMiseckas/SimpleCommands-Community/blob/main/docs/images/Target_Example.png)

Default parsers can be found within the **`CommandTargetParserMap`** class.

## Implemented Targets
These are the in-built targets that can be used as arguments.
Target | String Input Format | Example | Notes
-----|------- | ------------- | ----
**Default** | - | - | If no argument is given for target then command will target all game objects that contain the command method.
**Tag** | `[t:val]` `[tag:val]` | `[t:exampleTag]` `[tag:exampleTag]` | Targets all game objects with a given tag.
**Name** | `[n:val]` `[n:val]` | `[n:exampleName]` `[name:exampleName]` | Targets all game objects with a given name.
**Runtime Instance ID** | `[id:val]` | `[id:2352]` | Targets a specific object that contains that run time instance ID ![Instance ID Field](https://github.com/KMiseckas/SimpleCommands-Community/blob/main/docs/images/Instance_ID.png)

More targets can be added by following the [**Custom Target Parsing**](https://github.com/KMiseckas/SimpleCommands-Community/wiki/Custom-Target-Parsing) section.  

> Note: In some cases it could be easier to write a command that executes on targets provided by normal arguments to the methods parameters rather than writing your own [Target] parser.
