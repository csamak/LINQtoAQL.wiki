##Numeric Functions

All of the AQL numeric functions can be mapped to `System.Math`.

###Example
```csharp
    dv.FacebookUsers.Where(u => Math.Abs(u.id) > 32);
```
will generate
```
    for $u in dataset FacebookUsers where (numeric-abs($u.id) > 32) return $u
```

* numeric-abs : Math.Abs
* numeric-ceiling : Math.Ceiling
* numeric-floor : Math.Floor
* 