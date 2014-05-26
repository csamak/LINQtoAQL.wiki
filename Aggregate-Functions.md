##Aggregate Functions

All of the AQL string functions are mapped to extensions of `IEnumerable<T>` in `System.Linq` (normal LINQ aggregates).

###Example

```csharp
    dv.TwitterUsers.Select(i => i.friends_count).Sum()
```
will generate
```
    sum(for $i in dataset TwitterUsers return $i.friends_count)
```

For an example of each function, view the relevant [tests](https://github.com/csamak/LINQToAQL/blob/master/LINQToAQL.Test/QueryBuilding/AqlFunctions/Aggregate.cs).

###Supported Functions

* count : `Count()`
* avg : `Average()`
* sum : `Sum()`
* min : `Min()`
* max : `Max()`