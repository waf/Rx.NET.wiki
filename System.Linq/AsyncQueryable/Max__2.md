AsyncQueryable.Max&lt;TSource, TResult> Method (IAsyncQueryable&lt;TSource>, Expression&lt;Func&lt;TSource, TResult>>)
======================================================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncQueryable.Max``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}})"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll)

Syntax
------

```csharp
public static Task<TResult> Max<TSource, TResult>(
	this IAsyncQueryable<TSource> source,
	Expression<Func<TSource, TResult>> selector
)

```

#### Parameters

##### *source*
Type: [System.Linq.IAsyncQueryable][2]&lt;**TSource**>  

[Missing &lt;param name="source"/> documentation for "M:System.Linq.AsyncQueryable.Max``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}})"]


##### *selector*
Type: [System.Linq.Expressions.Expression][3]&lt;[Func][4]&lt;**TSource**, **TResult**>>  

[Missing &lt;param name="selector"/> documentation for "M:System.Linq.AsyncQueryable.Max``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}})"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.AsyncQueryable.Max``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}})"]


##### *TResult*

[Missing &lt;typeparam name="TResult"/> documentation for "M:System.Linq.AsyncQueryable.Max``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}})"]


#### Return Value
Type: [Task][5]&lt;**TResult**>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncQueryable.Max``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}})"]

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
[5]: http://msdn.microsoft.com/en-us/library/dd321424
[6]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[7]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[8]: README.md