AsyncEnumerable.Average&lt;TSource> Method (IAsyncEnumerable&lt;TSource>, Func&lt;TSource, Nullable&lt;Decimal>>, CancellationToken)
====================================================================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncEnumerable.Average``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,System.Nullable{System.Decimal}},System.Threading.CancellationToken)"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async (in System.Interactive.Async.dll)

Syntax
------

```csharp
public static Task<Nullable<decimal>> Average<TSource>(
	this IAsyncEnumerable<TSource> source,
	Func<TSource, Nullable<decimal>> selector,
	CancellationToken cancellationToken
)

```

#### Parameters

##### *source*
Type: [System.Collections.Generic.IAsyncEnumerable][2]&lt;**TSource**>  

[Missing &lt;param name="source"/> documentation for "M:System.Linq.AsyncEnumerable.Average``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,System.Nullable{System.Decimal}},System.Threading.CancellationToken)"]


##### *selector*
Type: [System.Func][3]&lt;**TSource**, [Nullable][4]&lt;[Decimal][5]>>  

[Missing &lt;param name="selector"/> documentation for "M:System.Linq.AsyncEnumerable.Average``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,System.Nullable{System.Decimal}},System.Threading.CancellationToken)"]


##### *cancellationToken*
Type: [System.Threading.CancellationToken][6]  

[Missing &lt;param name="cancellationToken"/> documentation for "M:System.Linq.AsyncEnumerable.Average``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,System.Nullable{System.Decimal}},System.Threading.CancellationToken)"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.AsyncEnumerable.Average``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,System.Nullable{System.Decimal}},System.Threading.CancellationToken)"]


#### Return Value
Type: [Task][7]&lt;[Nullable][4]&lt;[Decimal][5]>>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncEnumerable.Average``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,System.Nullable{System.Decimal}},System.Threading.CancellationToken)"]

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
[4]: http://msdn.microsoft.com/en-us/library/b3h38hb0
[5]: http://msdn.microsoft.com/en-us/library/1k2e8atx
[6]: http://msdn.microsoft.com/en-us/library/dd384802
[7]: http://msdn.microsoft.com/en-us/library/dd321424
[8]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[9]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[10]: README.md