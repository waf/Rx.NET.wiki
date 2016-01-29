AsyncEnumerable.Defer&lt;TSource> Method
========================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncEnumerable.Defer``1(System.Func{System.Collections.Generic.IAsyncEnumerable{``0}})"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async (in System.Interactive.Async.dll)

Syntax
------

```csharp
public static IAsyncEnumerable<TSource> Defer<TSource>(
	Func<IAsyncEnumerable<TSource>> factory
)

```

#### Parameters

##### *factory*
Type: [System.Func][2]&lt;[IAsyncEnumerable][3]&lt;**TSource**>>  

[Missing &lt;param name="factory"/> documentation for "M:System.Linq.AsyncEnumerable.Defer``1(System.Func{System.Collections.Generic.IAsyncEnumerable{``0}})"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.AsyncEnumerable.Defer``1(System.Func{System.Collections.Generic.IAsyncEnumerable{``0}})"]


#### Return Value
Type: [IAsyncEnumerable][3]&lt;**TSource**>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncEnumerable.Defer``1(System.Func{System.Collections.Generic.IAsyncEnumerable{``0}})"]


See Also
--------

#### Reference
[AsyncEnumerable Class][4]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb534960
[3]: ../../System.Collections.Generic/IAsyncEnumerable_1/README.md
[4]: README.md