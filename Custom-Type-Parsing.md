### Type Parsing
Type parsing is required so that when a command is issued the system knows how to convert the argument strings into their respective types. For example, if you give a command an \<int> as an argument then the system needs to know what logic to run to parse the text into an int, though an int being a simple example.

### Type Parser Attribute
Parsers under the hood are just functions that return an object from `string` input. Type parsers are defined using a `SCTypeParser` attribute above a function that will run the parsing logic. 

You can define your own methods as parsers using the `SCTypeParser` attribute by following several rules:
1. The method must be `Static`.
1. The method must have a return type of `Type` that you want to parse for.
1. The method must have a single parameter of `string`.

> The method can be private or public and be located within any package or class.

For example:
```c#
//Simple int parser - takes a string input and parses it into an `int` object.
[SCTypeParser]
private static int ParseInt(string s)
{
    return int.Parse(s);
}

//Random example of `MyEnemy` type parser. Example usage `SpawnEnemyCommand '20,EnemyName'`
[SCTypeParser]
private static Enemy ParseMyEnemy(string s)
{
    string[] data = s.split(,);

    //data[0] = 20
    //data[1] = EnemyName
 
    return new MyEnemy(int.Parse(data[0]), data[1]);
}
```

### Type Parser Class Override
If required, the system allows changes to how Types are parsed, created or retrieved. Simply extend `TypeParsersMap` and override the virtual functions to your specific needs and add to your own `SimpleCommands` main class.  

![Type Parser Override](https://github.com/KMiseckas/SimpleCommands-Community/blob/main/docs/images/Create%20Type%20Parser.png)

