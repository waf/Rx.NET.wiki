AsyncEnumerable.Using&lt;TSource, TResource> Method
===================================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncEnumerable.Using``2(System.Func{``1},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``0}})"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async (in System.Interactive.Async.dll)

Syntax
------

```csharp
public static IAsyncEnumerable<TSource> Using<TSource, TResource>(
	Func<TResource> resourceFactory,
	Func<TResource, IAsyncEnumerable<TSource>> enumerableFactory
)
where TResource : IDisposable

```

#### Parameters

##### *resourceFactory*
Type: [System.Func][2]&lt;**TResource**>  

[Missing &lt;param name="resourceFactory"/> documentation for "M:System.Linq.AsyncEnumerable.Using``2(System.Func{``1},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``0}})"]


##### *enumerableFactory*
Type: [System.Func][3]&lt;**TResource**, [IAsyncEnumerable][4]&lt;**TSource**>>  

[Missing &lt;param name="enumerableFactory"/> documentation for "M:System.Linq.AsyncEnumerable.Using``2(System.Func{``1},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``0}})"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.AsyncEnumerable.Using``2(System.Func{``1},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``0}})"]


##### *TResource*

[Missing &lt;typeparam name="TResource"/> documentation for "M:System.Linq.AsyncEnumerable.Using``2(System.Func{``1},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``0}})"]


#### Return Value
Type: [IAsyncEnumerable][4]&lt;**TSource**>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncEnumerable.Using``2(System.Func{``1},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``0}})"]


See Also
--------

#### Reference
[AsyncEnumerable Class][5]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb534960
[3]: http://msdn.microsoft.com/en-us/library/bb549151
[4]: ../../System.Collections.Generic/IAsyncEnumerable_1/README.md
[5]: README.md