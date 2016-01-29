AsyncEnumerable.ToDictionary&lt;TSource, TKey, TElement> Method (IAsyncEnumerable&lt;TSource>, Func&lt;TSource, TKey>, Func&lt;TSource, TElement>, IEqualityComparer&lt;TKey>, CancellationToken)
=================================================================================================================================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncEnumerable.ToDictionary``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async (in System.Interactive.Async.dll)

Syntax
------

```csharp
public static Task<Dictionary<TKey, TElement>> ToDictionary<TSource, TKey, TElement>(
	this IAsyncEnumerable<TSource> source,
	Func<TSource, TKey> keySelector,
	Func<TSource, TElement> elementSelector,
	IEqualityComparer<TKey> comparer,
	CancellationToken cancellationToken
)

```

#### Parameters

##### *source*
Type: [System.Collections.Generic.IAsyncEnumerable][2]&lt;**TSource**>  

[Missing &lt;param name="source"/> documentation for "M:System.Linq.AsyncEnumerable.ToDictionary``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"]


##### *keySelector*
Type: [System.Func][3]&lt;**TSource**, **TKey**>  

[Missing &lt;param name="keySelector"/> documentation for "M:System.Linq.AsyncEnumerable.ToDictionary``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"]


##### *elementSelector*
Type: [System.Func][3]&lt;**TSource**, **TElement**>  

[Missing &lt;param name="elementSelector"/> documentation for "M:System.Linq.AsyncEnumerable.ToDictionary``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"]


##### *comparer*
Type: [System.Collections.Generic.IEqualityComparer][4]&lt;**TKey**>  

[Missing &lt;param name="comparer"/> documentation for "M:System.Linq.AsyncEnumerable.ToDictionary``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"]


##### *cancellationToken*
Type: [System.Threading.CancellationToken][5]  

[Missing &lt;param name="cancellationToken"/> documentation for "M:System.Linq.AsyncEnumerable.ToDictionary``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.AsyncEnumerable.ToDictionary``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"]


##### *TKey*

[Missing &lt;typeparam name="TKey"/> documentation for "M:System.Linq.AsyncEnumerable.ToDictionary``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"]


##### *TElement*

[Missing &lt;typeparam name="TElement"/> documentation for "M:System.Linq.AsyncEnumerable.ToDictionary``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"]


#### Return Value
Type: [Task][6]&lt;[Dictionary][7]&lt;**TKey**, **TElement**>>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncEnumerable.ToDictionary``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IAsyncEnumerable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][8] or [Extension Methods (C# Programming Guide)][9].

See Also
--------

#### Reference
[AsyncEnumerable Class][10]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: ../../System.Collections.Generic/IAsyncEnumerable_1/README.md
[3]: http://msdn.microsoft.com/en-us/library/bb549151
[4]: http://msdn.microsoft.com/en-us/library/ms132151
[5]: http://msdn.microsoft.com/en-us/library/dd384802
[6]: http://msdn.microsoft.com/en-us/library/dd321424
[7]: http://msdn.microsoft.com/en-us/library/xfhwa508
[8]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[9]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[10]: README.md