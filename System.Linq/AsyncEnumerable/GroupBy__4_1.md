AsyncEnumerable.GroupBy&lt;TSource, TKey, TElement, TResult> Method (IAsyncEnumerable&lt;TSource>, Func&lt;TSource, TKey>, Func&lt;TSource, TElement>, Func&lt;TKey, IAsyncEnumerable&lt;TElement>, TResult>, IEqualityComparer&lt;TKey>)
=========================================================================================================================================================================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncEnumerable.GroupBy``4(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``2},``3},System.Collections.Generic.IEqualityComparer{``1})"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async (in System.Interactive.Async.dll)

Syntax
------

```csharp
public static IAsyncEnumerable<TResult> GroupBy<TSource, TKey, TElement, TResult>(
	this IAsyncEnumerable<TSource> source,
	Func<TSource, TKey> keySelector,
	Func<TSource, TElement> elementSelector,
	Func<TKey, IAsyncEnumerable<TElement>, TResult> resultSelector,
	IEqualityComparer<TKey> comparer
)

```

#### Parameters

##### *source*
Type: [System.Collections.Generic.IAsyncEnumerable][2]&lt;**TSource**>  

[Missing &lt;param name="source"/> documentation for "M:System.Linq.AsyncEnumerable.GroupBy``4(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``2},``3},System.Collections.Generic.IEqualityComparer{``1})"]


##### *keySelector*
Type: [System.Func][3]&lt;**TSource**, **TKey**>  

[Missing &lt;param name="keySelector"/> documentation for "M:System.Linq.AsyncEnumerable.GroupBy``4(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``2},``3},System.Collections.Generic.IEqualityComparer{``1})"]


##### *elementSelector*
Type: [System.Func][3]&lt;**TSource**, **TElement**>  

[Missing &lt;param name="elementSelector"/> documentation for "M:System.Linq.AsyncEnumerable.GroupBy``4(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``2},``3},System.Collections.Generic.IEqualityComparer{``1})"]


##### *resultSelector*
Type: [System.Func][4]&lt;**TKey**, [IAsyncEnumerable][2]&lt;**TElement**>, **TResult**>  

[Missing &lt;param name="resultSelector"/> documentation for "M:System.Linq.AsyncEnumerable.GroupBy``4(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``2},``3},System.Collections.Generic.IEqualityComparer{``1})"]


##### *comparer*
Type: [System.Collections.Generic.IEqualityComparer][5]&lt;**TKey**>  

[Missing &lt;param name="comparer"/> documentation for "M:System.Linq.AsyncEnumerable.GroupBy``4(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``2},``3},System.Collections.Generic.IEqualityComparer{``1})"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.AsyncEnumerable.GroupBy``4(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``2},``3},System.Collections.Generic.IEqualityComparer{``1})"]


##### *TKey*

[Missing &lt;typeparam name="TKey"/> documentation for "M:System.Linq.AsyncEnumerable.GroupBy``4(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``2},``3},System.Collections.Generic.IEqualityComparer{``1})"]


##### *TElement*

[Missing &lt;typeparam name="TElement"/> documentation for "M:System.Linq.AsyncEnumerable.GroupBy``4(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``2},``3},System.Collections.Generic.IEqualityComparer{``1})"]


##### *TResult*

[Missing &lt;typeparam name="TResult"/> documentation for "M:System.Linq.AsyncEnumerable.GroupBy``4(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``2},``3},System.Collections.Generic.IEqualityComparer{``1})"]


#### Return Value
Type: [IAsyncEnumerable][2]&lt;**TResult**>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncEnumerable.GroupBy``4(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``2},``3},System.Collections.Generic.IEqualityComparer{``1})"]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IAsyncEnumerable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][6] or [Extension Methods (C# Programming Guide)][7].

See Also
--------

#### Reference
[AsyncEnumerable Class][8]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: ../../System.Collections.Generic/IAsyncEnumerable_1/README.md
[3]: http://msdn.microsoft.com/en-us/library/bb549151
[4]: http://msdn.microsoft.com/en-us/library/bb534647
[5]: http://msdn.microsoft.com/en-us/library/ms132151
[6]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[7]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[8]: README.md