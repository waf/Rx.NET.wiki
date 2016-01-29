QueryableEx.Using&lt;TSource, TResource> Method (Func&lt;TResource>, Func&lt;TResource, IEnumerable&lt;TSource>>)
=================================================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.QueryableEx.Using``2(System.Func{``1},System.Func{``1,System.Collections.Generic.IEnumerable{``0}})"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Providers (in System.Interactive.Providers.dll)

Syntax
------

```csharp
public static IQueryable<TSource> Using<TSource, TResource>(
	Func<TResource> resourceFactory,
	Func<TResource, IEnumerable<TSource>> enumerableFactory
)
where TResource : IDisposable

```

#### Parameters

##### *resourceFactory*
Type: [System.Func][2]&lt;**TResource**>  

[Missing &lt;param name="resourceFactory"/> documentation for "M:System.Linq.QueryableEx.Using``2(System.Func{``1},System.Func{``1,System.Collections.Generic.IEnumerable{``0}})"]


##### *enumerableFactory*
Type: [System.Func][3]&lt;**TResource**, [IEnumerable][4]&lt;**TSource**>>  

[Missing &lt;param name="enumerableFactory"/> documentation for "M:System.Linq.QueryableEx.Using``2(System.Func{``1},System.Func{``1,System.Collections.Generic.IEnumerable{``0}})"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.QueryableEx.Using``2(System.Func{``1},System.Func{``1,System.Collections.Generic.IEnumerable{``0}})"]


##### *TResource*

[Missing &lt;typeparam name="TResource"/> documentation for "M:System.Linq.QueryableEx.Using``2(System.Func{``1},System.Func{``1,System.Collections.Generic.IEnumerable{``0}})"]


#### Return Value
Type: [IQueryable][5]&lt;**TSource**>  

[Missing &lt;returns> documentation for "M:System.Linq.QueryableEx.Using``2(System.Func{``1},System.Func{``1,System.Collections.Generic.IEnumerable{``0}})"]


See Also
--------

#### Reference
[QueryableEx Class][6]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb534960
[3]: http://msdn.microsoft.com/en-us/library/bb549151
[4]: http://msdn.microsoft.com/en-us/library/9eekhta0
[5]: http://msdn.microsoft.com/en-us/library/bb351562
[6]: README.md