QueryableEx.Using&lt;TSource, TResource> Method (IQueryProvider, Expression&lt;Func&lt;TResource>>, Expression&lt;Func&lt;TResource, IEnumerable&lt;TSource>>>)
===============================================================================================================================================================
Generates a sequence that's dependent on a resource object whose lifetime is determined by the sequence usage duration.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Providers (in System.Interactive.Providers.dll)

Syntax
------

```csharp
public static IQueryable<TSource> Using<TSource, TResource>(
	this IQueryProvider provider,
	Expression<Func<TResource>> resourceFactory,
	Expression<Func<TResource, IEnumerable<TSource>>> enumerableFactory
)
where TResource : IDisposable

```

#### Parameters

##### *provider*
Type: [System.Linq.IQueryProvider][2]  
Query provider.

##### *resourceFactory*
Type: [System.Linq.Expressions.Expression][3]&lt;[Func][4]&lt;**TResource**>>  
Resource factory function.

##### *enumerableFactory*
Type: [System.Linq.Expressions.Expression][3]&lt;[Func][5]&lt;**TResource**, [IEnumerable][6]&lt;**TSource**>>>  
Enumerable factory function, having access to the obtained resource.

#### Type Parameters

##### *TSource*
Source element type.

##### *TResource*
Resource type.

#### Return Value
Type: [IQueryable][7]&lt;**TSource**>  
Sequence whose use controls the lifetime of the associated obtained resource.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IQueryProvider][2]. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][8] or [Extension Methods (C# Programming Guide)][9].

See Also
--------

#### Reference
[QueryableEx Class][10]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb535034
[3]: http://msdn.microsoft.com/en-us/library/bb335710
[4]: http://msdn.microsoft.com/en-us/library/bb534960
[5]: http://msdn.microsoft.com/en-us/library/bb549151
[6]: http://msdn.microsoft.com/en-us/library/9eekhta0
[7]: http://msdn.microsoft.com/en-us/library/bb351562
[8]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[9]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[10]: README.md