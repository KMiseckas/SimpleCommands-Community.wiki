### Target Parsing
Target parsing is required so that when a command with a [Target] argument is issued the system knows how to convert the [Target] input string into the object that contains the method to invoke that command. For example, if you give a command a `[t=tagName]`  as a target then the system needs to know what logic to run to parse the provided text into a legitimate object target.

### Target Parser Attribute
Parsers under the hood are just functions that return an object array from `string` input. Type parsers are defined using a `SCTargetParser` attribute above a function that will run the parsing logic. 

You can define your own methods as parsers using the `SCTargetParser` attribute by following several rules:
1. The method must be `Static`.
1. The method must have a return type of `object[]` where the objects or single object will be returned for which to invoke the command on.
1. The method must have a single parameter of `string`.

> The method can be private or public and be located within any package or class.

For example:
```c#
//Simple int parser - takes a string input and parses it into an `int` object.
[SCTypeParser]
private static object ParseInt(string s)
{
    return int.Parse(s);
}

//Random example of `MyEnemy` type parser. Example usage `SpawnEnemyCommand '20,EnemyName'`
[SCTypeParser]
private static object ParseMyEnemy(string s)
{
    string[] data = s.split(,);

    //data[0] = 20
    //data[1] = EnemyName
 
    return new MyEnemy(int.Parse(data[0]), data[1]);
}
```

