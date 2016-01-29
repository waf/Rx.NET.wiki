AsyncQueryable.SelectMany&lt;TSource, TOther> Method (IAsyncQueryable&lt;TSource>, IAsyncEnumerable&lt;TOther>)
===============================================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncQueryable.SelectMany``2(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1})"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll)

Syntax
------

```csharp
public static IAsyncQueryable<TOther> SelectMany<TSource, TOther>(
	this IAsyncQueryable<TSource> source,
	IAsyncEnumerable<TOther> other
)

```

#### Parameters

##### *source*
Type: [System.Linq.IAsyncQueryable][2]&lt;**TSource**>  

[Missing &lt;param name="source"/> documentation for "M:System.Linq.AsyncQueryable.SelectMany``2(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1})"]


##### *other*
Type: [System.Collections.Generic.IAsyncEnumerable][3]&lt;**TOther**>  

[Missing &lt;param name="other"/> documentation for "M:System.Linq.AsyncQueryable.SelectMany``2(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1})"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.AsyncQueryable.SelectMany``2(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1})"]


##### *TOther*

[Missing &lt;typeparam name="TOther"/> documentation for "M:System.Linq.AsyncQueryable.SelectMany``2(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1})"]


#### Return Value
Type: [IAsyncQueryable][2]&lt;**TOther**>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncQueryable.SelectMany``2(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1})"]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IAsyncQueryable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][4] or [Extension Methods (C# Programming Guide)][5].

See Also
--------

#### Reference
[AsyncQueryable Class][6]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: ../IAsyncQueryable_1/README.md
[3]: ../../System.Collections.Generic/IAsyncEnumerable_1/README.md
[4]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[5]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[6]: README.md