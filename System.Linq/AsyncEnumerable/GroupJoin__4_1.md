AsyncEnumerable.GroupJoin&lt;TOuter, TInner, TKey, TResult> Method (IAsyncEnumerable&lt;TOuter>, IAsyncEnumerable&lt;TInner>, Func&lt;TOuter, TKey>, Func&lt;TInner, TKey>, Func&lt;TOuter, IAsyncEnumerable&lt;TInner>, TResult>, IEqualityComparer&lt;TKey>)
==============================================================================================================================================================================================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncEnumerable.GroupJoin``4(System.Collections.Generic.IAsyncEnumerable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Func{``0,``2},System.Func{``1,``2},System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3},System.Collections.Generic.IEqualityComparer{``2})"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async (in System.Interactive.Async.dll)

Syntax
------

```csharp
public static IAsyncEnumerable<TResult> GroupJoin<TOuter, TInner, TKey, TResult>(
	this IAsyncEnumerable<TOuter> outer,
	IAsyncEnumerable<TInner> inner,
	Func<TOuter, TKey> outerKeySelector,
	Func<TInner, TKey> innerKeySelector,
	Func<TOuter, IAsyncEnumerable<TInner>, TResult> resultSelector,
	IEqualityComparer<TKey> comparer
)

```

#### Parameters

##### *outer*
Type: [System.Collections.Generic.IAsyncEnumerable][2]&lt;**TOuter**>  

[Missing &lt;param name="outer"/> documentation for "M:System.Linq.AsyncEnumerable.GroupJoin``4(System.Collections.Generic.IAsyncEnumerable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Func{``0,``2},System.Func{``1,``2},System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3},System.Collections.Generic.IEqualityComparer{``2})"]


##### *inner*
Type: [System.Collections.Generic.IAsyncEnumerable][2]&lt;**TInner**>  

[Missing &lt;param name="inner"/> documentation for "M:System.Linq.AsyncEnumerable.GroupJoin``4(System.Collections.Generic.IAsyncEnumerable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Func{``0,``2},System.Func{``1,``2},System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3},System.Collections.Generic.IEqualityComparer{``2})"]


##### *outerKeySelector*
Type: [System.Func][3]&lt;**TOuter**, **TKey**>  

[Missing &lt;param name="outerKeySelector"/> documentation for "M:System.Linq.AsyncEnumerable.GroupJoin``4(System.Collections.Generic.IAsyncEnumerable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Func{``0,``2},System.Func{``1,``2},System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3},System.Collections.Generic.IEqualityComparer{``2})"]


##### *innerKeySelector*
Type: [System.Func][3]&lt;**TInner**, **TKey**>  

[Missing &lt;param name="innerKeySelector"/> documentation for "M:System.Linq.AsyncEnumerable.GroupJoin``4(System.Collections.Generic.IAsyncEnumerable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Func{``0,``2},System.Func{``1,``2},System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3},System.Collections.Generic.IEqualityComparer{``2})"]


##### *resultSelector*
Type: [System.Func][4]&lt;**TOuter**, [IAsyncEnumerable][2]&lt;**TInner**>, **TResult**>  

[Missing &lt;param name="resultSelector"/> documentation for "M:System.Linq.AsyncEnumerable.GroupJoin``4(System.Collections.Generic.IAsyncEnumerable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Func{``0,``2},System.Func{``1,``2},System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3},System.Collections.Generic.IEqualityComparer{``2})"]


##### *comparer*
Type: [System.Collections.Generic.IEqualityComparer][5]&lt;**TKey**>  

[Missing &lt;param name="comparer"/> documentation for "M:System.Linq.AsyncEnumerable.GroupJoin``4(System.Collections.Generic.IAsyncEnumerable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Func{``0,``2},System.Func{``1,``2},System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3},System.Collections.Generic.IEqualityComparer{``2})"]


#### Type Parameters

##### *TOuter*

[Missing &lt;typeparam name="TOuter"/> documentation for "M:System.Linq.AsyncEnumerable.GroupJoin``4(System.Collections.Generic.IAsyncEnumerable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Func{``0,``2},System.Func{``1,``2},System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3},System.Collections.Generic.IEqualityComparer{``2})"]


##### *TInner*

[Missing &lt;typeparam name="TInner"/> documentation for "M:System.Linq.AsyncEnumerable.GroupJoin``4(System.Collections.Generic.IAsyncEnumerable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Func{``0,``2},System.Func{``1,``2},System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3},System.Collections.Generic.IEqualityComparer{``2})"]


##### *TKey*

[Missing &lt;typeparam name="TKey"/> documentation for "M:System.Linq.AsyncEnumerable.GroupJoin``4(System.Collections.Generic.IAsyncEnumerable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Func{``0,``2},System.Func{``1,``2},System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3},System.Collections.Generic.IEqualityComparer{``2})"]


##### *TResult*

[Missing &lt;typeparam name="TResult"/> documentation for "M:System.Linq.AsyncEnumerable.GroupJoin``4(System.Collections.Generic.IAsyncEnumerable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Func{``0,``2},System.Func{``1,``2},System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3},System.Collections.Generic.IEqualityComparer{``2})"]


#### Return Value
Type: [IAsyncEnumerable][2]&lt;**TResult**>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncEnumerable.GroupJoin``4(System.Collections.Generic.IAsyncEnumerable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Func{``0,``2},System.Func{``1,``2},System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3},System.Collections.Generic.IEqualityComparer{``2})"]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IAsyncEnumerable][2]&lt;**TOuter**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][6] or [Extension Methods (C# Programming Guide)][7].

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