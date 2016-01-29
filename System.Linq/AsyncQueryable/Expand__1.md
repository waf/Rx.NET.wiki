AsyncQueryable.Expand&lt;TSource> Method
========================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncQueryable.Expand``1(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``0}}})"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll)

Syntax
------

```csharp
public static IAsyncQueryable<TSource> Expand<TSource>(
	this IAsyncQueryable<TSource> source,
	Expression<Func<TSource, IAsyncEnumerable<TSource>>> selector
)

```

#### Parameters

##### *source*
Type: [System.Linq.IAsyncQueryable][2]&lt;**TSource**>  

[Missing &lt;param name="source"/> documentation for "M:System.Linq.AsyncQueryable.Expand``1(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``0}}})"]


##### *selector*
Type: [System.Linq.Expressions.Expression][3]&lt;[Func][4]&lt;**TSource**, [IAsyncEnumerable][5]&lt;**TSource**>>>  

[Missing &lt;param name="selector"/> documentation for "M:System.Linq.AsyncQueryable.Expand``1(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``0}}})"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.AsyncQueryable.Expand``1(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``0}}})"]


#### Return Value
Type: [IAsyncQueryable][2]&lt;**TSource**>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncQueryable.Expand``1(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``0}}})"]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IAsyncQueryable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][6] or [Extension Methods (C# Programming Guide)][7].

See Also
--------

#### Reference
[AsyncQueryable Class][8]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: ../IAsyncQueryable_1/README.md
[3]: http://msdn.microsoft.com/en-us/library/bb335710
[4]: http://msdn.microsoft.com/en-us/library/bb549151
[5]: ../../System.Collections.Generic/IAsyncEnumerable_1/README.md
[6]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[7]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[8]: README.md