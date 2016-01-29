QueryableEx.Memoize&lt;TSource, TResult> Method (IEnumerable&lt;TSource>, Int32, Func&lt;IEnumerable&lt;TSource>, IEnumerable&lt;TResult>>)
===========================================================================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.QueryableEx.Memoize``2(System.Collections.Generic.IEnumerable{``0},System.Int32,System.Func{System.Collections.Generic.IEnumerable{``0},System.Collections.Generic.IEnumerable{``1}})"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Providers (in System.Interactive.Providers.dll)

Syntax
------

```csharp
public static IEnumerable<TResult> Memoize<TSource, TResult>(
	IEnumerable<TSource> source,
	int readerCount,
	Func<IEnumerable<TSource>, IEnumerable<TResult>> selector
)

```

#### Parameters

##### *source*
Type: [System.Collections.Generic.IEnumerable][2]&lt;**TSource**>  

[Missing &lt;param name="source"/> documentation for "M:System.Linq.QueryableEx.Memoize``2(System.Collections.Generic.IEnumerable{``0},System.Int32,System.Func{System.Collections.Generic.IEnumerable{``0},System.Collections.Generic.IEnumerable{``1}})"]


##### *readerCount*
Type: [System.Int32][3]  

[Missing &lt;param name="readerCount"/> documentation for "M:System.Linq.QueryableEx.Memoize``2(System.Collections.Generic.IEnumerable{``0},System.Int32,System.Func{System.Collections.Generic.IEnumerable{``0},System.Collections.Generic.IEnumerable{``1}})"]


##### *selector*
Type: [System.Func][4]&lt;[IEnumerable][2]&lt;**TSource**>, [IEnumerable][2]&lt;**TResult**>>  

[Missing &lt;param name="selector"/> documentation for "M:System.Linq.QueryableEx.Memoize``2(System.Collections.Generic.IEnumerable{``0},System.Int32,System.Func{System.Collections.Generic.IEnumerable{``0},System.Collections.Generic.IEnumerable{``1}})"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.QueryableEx.Memoize``2(System.Collections.Generic.IEnumerable{``0},System.Int32,System.Func{System.Collections.Generic.IEnumerable{``0},System.Collections.Generic.IEnumerable{``1}})"]


##### *TResult*

[Missing &lt;typeparam name="TResult"/> documentation for "M:System.Linq.QueryableEx.Memoize``2(System.Collections.Generic.IEnumerable{``0},System.Int32,System.Func{System.Collections.Generic.IEnumerable{``0},System.Collections.Generic.IEnumerable{``1}})"]


#### Return Value
Type: [IEnumerable][2]&lt;**TResult**>  

[Missing &lt;returns> documentation for "M:System.Linq.QueryableEx.Memoize``2(System.Collections.Generic.IEnumerable{``0},System.Int32,System.Func{System.Collections.Generic.IEnumerable{``0},System.Collections.Generic.IEnumerable{``1}})"]


See Also
--------

#### Reference
[QueryableEx Class][5]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/9eekhta0
[3]: http://msdn.microsoft.com/en-us/library/td2s409d
[4]: http://msdn.microsoft.com/en-us/library/bb549151
[5]: README.md