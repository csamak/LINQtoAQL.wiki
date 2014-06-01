##Other Functions

###Example

```csharp
    IQueryable<FacebookUser> query = from fbu in dv.FacebookUsers
                where (fbu.employment.Any(e => e.EndDate == null))
                select fbu;
```
will generate
```
    for $fbu in dataset FacebookUsers where (some $e in $fbu.employment satisfies is-null($e.end-date)) return $fbu
```

###Supported Functions

* is-null : `null` or `!myVar.HasValue` for nullable types
* switch-case is **not supported**