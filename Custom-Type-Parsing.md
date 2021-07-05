### Type Parsing
Type parsing is required so that when a command is issued, the system would know what each string in the command arguments should be converted

### Type Parser Attribute
Type parsers are defined using a `SCTypeParser` attribute above a method that will run the parsing logic. 

```c#
//Simple int parser - takes a string input and parses into an `int` object.
[SCAttribute]
private static object ParseInt(string s)
{
    return int.Parse(s);
}
```