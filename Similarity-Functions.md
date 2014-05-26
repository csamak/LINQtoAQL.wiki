##Similarity Functions

AQL similarity functions are "remote only" functions.

A .NET BCL equivalent is not used and the .NET methods cannot be evaluated locally.

They only exist to support LINQToAQL, and using them outside of an `AqlQueryable` will result in an `AsterixRemoteOnlyException`.

Similarity functions are implemented as extension methods in the `LINQToAql.Similarity` namespace.

###Example

```csharp
    dv.FacebookUsers.Where(u => u.name.EditDistanceCheck("Suzanna Tilson", 2))
```
will generate
```
    for $u in dataset FacebookUsers where edit-distance-check($u.name, \"Suzanna Tilson\", 2) return $u
```

For an example of each function, view the relevant [tests](https://github.com/csamak/LINQToAQL/blob/master/LINQToAQL.Test/QueryBuilding/AqlFunctions/Similarity.cs).

###Supported Functions

* edit-distance : `str.EditDistance(otherStr)` or `myList.EditDistance(otherList)`
* edit-distance-check : `str.EditDistanceCheck(other, 4)` or `list.EditDistanceCheck(other, 3)`
* similarity-jaccard : `list.Jaccard(otherList)`
* similarity-jaccard-check : `list.JaccardkCheck(other, threshold)`