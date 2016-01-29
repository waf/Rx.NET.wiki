AsyncEnumerable.SelectMany&lt;TSource, TResult> Method (IAsyncEnumerable&lt;TSource>, Func&lt;TSource, Int32, IAsyncEnumerable&lt;TResult>>)
============================================================================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncEnumerable.SelectMany``2(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}})"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async (in System.Interactive.Async.dll)

Syntax
------

```csharp
public static IAsyncEnumerable<TResult> SelectMany<TSource, TResult>(
	this IAsyncEnumerable<TSource> source,
	Func<TSource, int, IAsyncEnumerable<TResult>> selector
)

```

#### Parameters

##### *source*
Type: [System.Collections.Generic.IAsyncEnumerable][2]&lt;**TSource**>  

[Missing &lt;param name="source"/> documentation for "M:System.Linq.AsyncEnumerable.SelectMany``2(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}})"]


##### *selector*
Type: [System.Func][3]&lt;**TSource**, [Int32][4], [IAsyncEnumerable][2]&lt;**TResult**>>  

[Missing &lt;param name="selector"/> documentation for "M:System.Linq.AsyncEnumerable.SelectMany``2(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}})"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.AsyncEnumerable.SelectMany``2(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}})"]


##### *TResult*

[Missing &lt;typeparam name="TResult"/> documentation for "M:System.Linq.AsyncEnumerable.SelectMany``2(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}})"]


#### Return Value
Type: [IAsyncEnumerable][2]&lt;**TResult**>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncEnumerable.SelectMany``2(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}})"]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IAsyncEnumerable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][5] or [Extension Methods (C# Programming Guide)][6].

See Also
--------

#### Reference
[AsyncEnumerable Class][7]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: ../../System.Collections.Generic/IAsyncEnumerable_1/README.md
[3]: http://msdn.microsoft.com/en-us/library/bb534647
[4]: http://msdn.microsoft.com/en-us/library/td2s409d
[5]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[6]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[7]: README.md