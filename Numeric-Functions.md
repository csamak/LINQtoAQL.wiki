##Numeric Functions

All of the AQL numeric functions are mapped to `System.Math`.

###Example

```csharp
    dv.FacebookUsers.Where(u => Math.Abs(u.id) > 32);
```
will generate
```
    for $u in dataset FacebookUsers where (numeric-abs($u.id) > 32) return $u
```

For an example of each function, view the relevant [tests](https://github.com/csamak/LINQToAQL/blob/master/LINQToAQL.Test/QueryBuilding/AqlFunctions/Numeric.cs).

###Supported Functions

* numeric-abs : ```Math.Abs```
* numeric-ceiling : ```Math.Ceiling```
* numeric-floor : ```Math.Floor```
* numeric-round is currently **not supported**
* numeric-round-half-to-even  
    Any of 
    * ```Math.Round(double)```
    * ```Math.Round(decimal)```
    * ```Math.Round(double, MidpointRounding.ToEven)```  
    Note that Math.Round defaults to MidpointRounding.ToEven