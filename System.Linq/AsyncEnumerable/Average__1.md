AsyncEnumerable.Average&lt;TSource> Method (IAsyncEnumerable&lt;TSource>, Func&lt;TSource, Decimal>)
====================================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncEnumerable.Average``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,System.Decimal})"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async (in System.Interactive.Async.dll)

Syntax
------

```csharp
public static Task<decimal> Average<TSource>(
	this IAsyncEnumerable<TSource> source,
	Func<TSource, decimal> selector
)

```

#### Parameters

##### *source*
Type: [System.Collections.Generic.IAsyncEnumerable][2]&lt;**TSource**>  

[Missing &lt;param name="source"/> documentation for "M:System.Linq.AsyncEnumerable.Average``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,System.Decimal})"]


##### *selector*
Type: [System.Func][3]&lt;**TSource**, [Decimal][4]>  

[Missing &lt;param name="selector"/> documentation for "M:System.Linq.AsyncEnumerable.Average``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,System.Decimal})"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.AsyncEnumerable.Average``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,System.Decimal})"]


#### Return Value
Type: [Task][5]&lt;[Decimal][4]>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncEnumerable.Average``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,System.Decimal})"]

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
[4]: http://msdn.microsoft.com/en-us/library/1k2e8atx
[5]: http://msdn.microsoft.com/en-us/library/dd321424
[6]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[7]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[8]: README.md