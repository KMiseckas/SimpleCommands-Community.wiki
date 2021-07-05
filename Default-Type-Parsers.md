### Default Type Parsers
SimpleCommands project comes with several in-built types that can be used as arguments for commands. More types can be added by following the steps in [**Custom Type Parsing**](https://github.com/KMiseckas/SimpleCommands-Community/wiki/Custom-Type-Parsing).  
  
In summary, if a `SCCommand` attribute is added to a method that contains arguments of types that are not in the parser collection, then the command will not work.

Default parsers can be found within the **`DefaultTypeParsers`** class and can be overridden if desired by following instructions in the  [**Custom Type Parsing**](https://github.com/KMiseckas/SimpleCommands-Community/wiki/Custom-Type-Parsing) section.  

## Implemented Types
These are the in-built types that can be used as arguments.
Type | String Input Format | Example | Notes
-----|------- | ------------- | ----
**int** | `val` |`1`, `2` and etc 
**float** | `val` | `1`, `1.5` and etc
**double** | `val`| `1`, `1.5` and etc
**long** | `val` | `1`, `1.5` and etc
**byte** | `val` | `10000` etc
**uint** | `val` | `1`, `2` and etc
**bool** |`val`| `true` or `false`
**string** | `val`| `text` or `”text with spaces` or `’text with “quotation”’`
**char** | `val` | `c`
**GameObject** | `id:InstanceIDVal` or `n:NameVal` or `t:TagVal`| `id:23353` or `n:objectName` or `t:tagName` | Returns first gameobject with specified arguments
**GameObject[]** | `id:InstanceIDVal` or `n:NameVal` or `t:TagVal`| `id:23353` or `n:objectName` or `t:tagName` | Returns all gameobjects with specified arguments
**Vector2** | `(val, val)` | `(10,20)`
**Vector3** | `(val, val, val)` | `(10,20,30)`
**Vector4** | `(val, val, val, val)` | `(10,20,30,40)`
**Rect** | `(val, val, val, val)` | `(10,20,30,40)`

As noted above, the difference between float, int or double does not need to be suffixed using `f`, `d`, or any symbol. This is because the commands are processed on the game initialization and so they will already know what the value that has been provided should be converted to.
