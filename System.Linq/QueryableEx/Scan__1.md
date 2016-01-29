QueryableEx.Scan&lt;TSource> Method (IEnumerable&lt;TSource>, Func&lt;TSource, TSource, TSource>)
=================================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.QueryableEx.Scan``1(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``0,``0})"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Providers (in System.Interactive.Providers.dll)

Syntax
------

```csharp
public static IEnumerable<TSource> Scan<TSource>(
	IEnumerable<TSource> source,
	Func<TSource, TSource, TSource> accumulator
)

```

#### Parameters

##### *source*
Type: [System.Collections.Generic.IEnumerable][2]&lt;**TSource**>  

[Missing &lt;param name="source"/> documentation for "M:System.Linq.QueryableEx.Scan``1(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``0,``0})"]


##### *accumulator*
Type: [System.Func][3]&lt;**TSource**, **TSource**, **TSource**>  

[Missing &lt;param name="accumulator"/> documentation for "M:System.Linq.QueryableEx.Scan``1(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``0,``0})"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.QueryableEx.Scan``1(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``0,``0})"]


#### Return Value
Type: [IEnumerable][2]&lt;**TSource**>  

[Missing &lt;returns> documentation for "M:System.Linq.QueryableEx.Scan``1(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``0,``0})"]


See Also
--------

#### Reference
[QueryableEx Class][4]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/9eekhta0
[3]: http://msdn.microsoft.com/en-us/library/bb534647
[4]: README.md