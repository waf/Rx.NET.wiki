AsyncEnumerable.Min&lt;TSource, TResult> Method (IAsyncEnumerable&lt;TSource>, Func&lt;TSource, TResult>, CancellationToken)
============================================================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncEnumerable.Min``2(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Threading.CancellationToken)"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async (in System.Interactive.Async.dll)

Syntax
------

```csharp
public static Task<TResult> Min<TSource, TResult>(
	this IAsyncEnumerable<TSource> source,
	Func<TSource, TResult> selector,
	CancellationToken cancellationToken
)

```

#### Parameters

##### *source*
Type: [System.Collections.Generic.IAsyncEnumerable][2]&lt;**TSource**>  

[Missing &lt;param name="source"/> documentation for "M:System.Linq.AsyncEnumerable.Min``2(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Threading.CancellationToken)"]


##### *selector*
Type: [System.Func][3]&lt;**TSource**, **TResult**>  

[Missing &lt;param name="selector"/> documentation for "M:System.Linq.AsyncEnumerable.Min``2(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Threading.CancellationToken)"]


##### *cancellationToken*
Type: [System.Threading.CancellationToken][4]  

[Missing &lt;param name="cancellationToken"/> documentation for "M:System.Linq.AsyncEnumerable.Min``2(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Threading.CancellationToken)"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.AsyncEnumerable.Min``2(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Threading.CancellationToken)"]


##### *TResult*

[Missing &lt;typeparam name="TResult"/> documentation for "M:System.Linq.AsyncEnumerable.Min``2(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Threading.CancellationToken)"]


#### Return Value
Type: [Task][5]&lt;**TResult**>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncEnumerable.Min``2(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Threading.CancellationToken)"]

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
[4]: http://msdn.microsoft.com/en-us/library/dd384802
[5]: http://msdn.microsoft.com/en-us/library/dd321424
[6]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[7]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[8]: README.md