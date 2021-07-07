### Target Parsing
Target parsing is required so that when a command with a [Target] argument is issued the system knows how to convert the [Target] input string into the object that contains the method to invoke that command. For example, if you give a command a `[t=tagName]`  as a target then the system needs to know what logic to run to parse the provided text into a legitimate object target.

### Target Parser Attribute
Parsers under the hood are just functions that return an object array from `string` input. Target parsers are defined using a `SCTargetParser` attribute above a function that will run the parsing logic. 

You can define your own methods as parsers using the `SCTargetParser` attribute by following several rules:
1. The method must be `Static`.
1. The method must have a return type of `object[]` where the objects or single object will be returned.
1. The method must have two parameters of type `SCCommand` and `string` respectively.
1. The attribute takes a `key` argument that has to be used when adding a `[Target]` argument for a command (see example below).

> The method can be private or public and be located within any package or class.

For example:
```c#
// The `[Target]` argument would look as follows: [Enemy=ExampleEnemy]
[SCTargetParser("Enemy"]
private static object[] ParseEnemyTarget(SCCommand c, string s)
{
    return ...;//Parse logic to find a correct Enemy object
}
```
### Target Parser Class Override
If required, the system allows changes to how Targets are parsed, created, or retrieved. Simply extend `TargetParsersMap` and override the virtual functions to your specific needs and add to your own `SimpleCommands` main class.  

![Target Parser Override](https://github.com/KMiseckas/SimpleCommands-Community/blob/main/docs/images/Target%20Parser.png)


