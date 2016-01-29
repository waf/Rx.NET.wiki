AsyncQueryable.Scan&lt;TSource> Method (IAsyncQueryable&lt;TSource>, Expression&lt;Func&lt;TSource, TSource, TSource>>)
=======================================================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncQueryable.Scan``1(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``0,``0}})"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll)

Syntax
------

```csharp
public static IAsyncQueryable<TSource> Scan<TSource>(
	this IAsyncQueryable<TSource> source,
	Expression<Func<TSource, TSource, TSource>> accumulator
)

```

#### Parameters

##### *source*
Type: [System.Linq.IAsyncQueryable][2]&lt;**TSource**>  

[Missing &lt;param name="source"/> documentation for "M:System.Linq.AsyncQueryable.Scan``1(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``0,``0}})"]


##### *accumulator*
Type: [System.Linq.Expressions.Expression][3]&lt;[Func][4]&lt;**TSource**, **TSource**, **TSource**>>  

[Missing &lt;param name="accumulator"/> documentation for "M:System.Linq.AsyncQueryable.Scan``1(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``0,``0}})"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.AsyncQueryable.Scan``1(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``0,``0}})"]


#### Return Value
Type: [IAsyncQueryable][2]&lt;**TSource**>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncQueryable.Scan``1(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``0,``0}})"]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IAsyncQueryable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][5] or [Extension Methods (C# Programming Guide)][6].

See Also
--------

#### Reference
[AsyncQueryable Class][7]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: ../IAsyncQueryable_1/README.md
[3]: http://msdn.microsoft.com/en-us/library/bb335710
[4]: http://msdn.microsoft.com/en-us/library/bb534647
[5]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[6]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[7]: README.md