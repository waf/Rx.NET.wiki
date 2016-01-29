EnumerableEx.Using&lt;TSource, TResource> Method
================================================
Generates a sequence that's dependent on a resource object whose lifetime is determined by the sequence usage duration.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static IEnumerable<TSource> Using<TSource, TResource>(
	Func<TResource> resourceFactory,
	Func<TResource, IEnumerable<TSource>> enumerableFactory
)
where TResource : IDisposable

```

#### Parameters

##### *resourceFactory*
Type: [System.Func][2]&lt;**TResource**>  
Resource factory function.

##### *enumerableFactory*
Type: [System.Func][3]&lt;**TResource**, [IEnumerable][4]&lt;**TSource**>>  
Enumerable factory function, having access to the obtained resource.

#### Type Parameters

##### *TSource*
Source element type.

##### *TResource*
Resource type.

#### Return Value
Type: [IEnumerable][4]&lt;**TSource**>  
Sequence whose use controls the lifetime of the associated obtained resource.

See Also
--------

#### Reference
[EnumerableEx Class][5]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb534960
[3]: http://msdn.microsoft.com/en-us/library/bb549151
[4]: http://msdn.microsoft.com/en-us/library/9eekhta0
[5]: README.md