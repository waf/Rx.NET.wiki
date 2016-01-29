QueryableEx.DistinctUntilChanged&lt;TSource, TKey> Method (IEnumerable&lt;TSource>, Func&lt;TSource, TKey>, IEqualityComparer&lt;TKey>)
=======================================================================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.QueryableEx.DistinctUntilChanged``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1},System.Collections.Generic.IEqualityComparer{``1})"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Providers (in System.Interactive.Providers.dll)

Syntax
------

```csharp
public static IEnumerable<TSource> DistinctUntilChanged<TSource, TKey>(
	IEnumerable<TSource> source,
	Func<TSource, TKey> keySelector,
	IEqualityComparer<TKey> comparer
)

```

#### Parameters

##### *source*
Type: [System.Collections.Generic.IEnumerable][2]&lt;**TSource**>  

[Missing &lt;param name="source"/> documentation for "M:System.Linq.QueryableEx.DistinctUntilChanged``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1},System.Collections.Generic.IEqualityComparer{``1})"]


##### *keySelector*
Type: [System.Func][3]&lt;**TSource**, **TKey**>  

[Missing &lt;param name="keySelector"/> documentation for "M:System.Linq.QueryableEx.DistinctUntilChanged``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1},System.Collections.Generic.IEqualityComparer{``1})"]


##### *comparer*
Type: [System.Collections.Generic.IEqualityComparer][4]&lt;**TKey**>  

[Missing &lt;param name="comparer"/> documentation for "M:System.Linq.QueryableEx.DistinctUntilChanged``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1},System.Collections.Generic.IEqualityComparer{``1})"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.QueryableEx.DistinctUntilChanged``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1},System.Collections.Generic.IEqualityComparer{``1})"]


##### *TKey*

[Missing &lt;typeparam name="TKey"/> documentation for "M:System.Linq.QueryableEx.DistinctUntilChanged``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1},System.Collections.Generic.IEqualityComparer{``1})"]


#### Return Value
Type: [IEnumerable][2]&lt;**TSource**>  

[Missing &lt;returns> documentation for "M:System.Linq.QueryableEx.DistinctUntilChanged``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1},System.Collections.Generic.IEqualityComparer{``1})"]


See Also
--------

#### Reference
[QueryableEx Class][5]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/9eekhta0
[3]: http://msdn.microsoft.com/en-us/library/bb549151
[4]: http://msdn.microsoft.com/en-us/library/ms132151
[5]: README.md