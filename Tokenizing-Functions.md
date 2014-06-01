##Tokenizing Functions

All of the AQL tokenizing functions are mapped to `System.String`.

###Example

```csharp
    dv.FacebookUsers.Select(u => u.name.Split(' '));
```
will generate
```
    for $u in dataset FacebookUsers return word-tokens($u.name)
```

For an example of each function, view the relevant [tests](https://github.com/csamak/LINQToAQL/blob/master/LINQToAQL.Test/QueryBuilding/AqlFunctions/Tokenizing.cs).

###Supported Functions

* word-tokens : `myString.Split(' ')`