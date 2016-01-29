AsyncEnumerable.Finally&lt;TSource> Method
==========================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncEnumerable.Finally``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Action)"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async (in System.Interactive.Async.dll)

Syntax
------

```csharp
public static IAsyncEnumerable<TSource> Finally<TSource>(
	this IAsyncEnumerable<TSource> source,
	Action finallyAction
)

```

#### Parameters

##### *source*
Type: [System.Collections.Generic.IAsyncEnumerable][2]&lt;**TSource**>  

[Missing &lt;param name="source"/> documentation for "M:System.Linq.AsyncEnumerable.Finally``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Action)"]


##### *finallyAction*
Type: [System.Action][3]  

[Missing &lt;param name="finallyAction"/> documentation for "M:System.Linq.AsyncEnumerable.Finally``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Action)"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.AsyncEnumerable.Finally``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Action)"]


#### Return Value
Type: [IAsyncEnumerable][2]&lt;**TSource**>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncEnumerable.Finally``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Action)"]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IAsyncEnumerable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][4] or [Extension Methods (C# Programming Guide)][5].

See Also
--------

#### Reference
[AsyncEnumerable Class][6]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: ../../System.Collections.Generic/IAsyncEnumerable_1/README.md
[3]: http://msdn.microsoft.com/en-us/library/bb534741
[4]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[5]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[6]: README.md