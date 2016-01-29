AsyncQueryable.Aggregate&lt;TSource, TAccumulate, TResult> Method (IAsyncQueryable&lt;TSource>, TAccumulate, Expression&lt;Func&lt;TAccumulate, TSource, TAccumulate>>, Expression&lt;Func&lt;TAccumulate, TResult>>)
=====================================================================================================================================================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncQueryable.Aggregate``3(System.Linq.IAsyncQueryable{``0},``1,System.Linq.Expressions.Expression{System.Func{``1,``0,``1}},System.Linq.Expressions.Expression{System.Func{``1,``2}})"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll)

Syntax
------

```csharp
public static Task<TResult> Aggregate<TSource, TAccumulate, TResult>(
	this IAsyncQueryable<TSource> source,
	TAccumulate seed,
	Expression<Func<TAccumulate, TSource, TAccumulate>> accumulator,
	Expression<Func<TAccumulate, TResult>> resultSelector
)

```

#### Parameters

##### *source*
Type: [System.Linq.IAsyncQueryable][2]&lt;**TSource**>  

[Missing &lt;param name="source"/> documentation for "M:System.Linq.AsyncQueryable.Aggregate``3(System.Linq.IAsyncQueryable{``0},``1,System.Linq.Expressions.Expression{System.Func{``1,``0,``1}},System.Linq.Expressions.Expression{System.Func{``1,``2}})"]


##### *seed*
Type: **TAccumulate**  

[Missing &lt;param name="seed"/> documentation for "M:System.Linq.AsyncQueryable.Aggregate``3(System.Linq.IAsyncQueryable{``0},``1,System.Linq.Expressions.Expression{System.Func{``1,``0,``1}},System.Linq.Expressions.Expression{System.Func{``1,``2}})"]


##### *accumulator*
Type: [System.Linq.Expressions.Expression][3]&lt;[Func][4]&lt;**TAccumulate**, **TSource**, **TAccumulate**>>  

[Missing &lt;param name="accumulator"/> documentation for "M:System.Linq.AsyncQueryable.Aggregate``3(System.Linq.IAsyncQueryable{``0},``1,System.Linq.Expressions.Expression{System.Func{``1,``0,``1}},System.Linq.Expressions.Expression{System.Func{``1,``2}})"]


##### *resultSelector*
Type: [System.Linq.Expressions.Expression][3]&lt;[Func][5]&lt;**TAccumulate**, **TResult**>>  

[Missing &lt;param name="resultSelector"/> documentation for "M:System.Linq.AsyncQueryable.Aggregate``3(System.Linq.IAsyncQueryable{``0},``1,System.Linq.Expressions.Expression{System.Func{``1,``0,``1}},System.Linq.Expressions.Expression{System.Func{``1,``2}})"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.AsyncQueryable.Aggregate``3(System.Linq.IAsyncQueryable{``0},``1,System.Linq.Expressions.Expression{System.Func{``1,``0,``1}},System.Linq.Expressions.Expression{System.Func{``1,``2}})"]


##### *TAccumulate*

[Missing &lt;typeparam name="TAccumulate"/> documentation for "M:System.Linq.AsyncQueryable.Aggregate``3(System.Linq.IAsyncQueryable{``0},``1,System.Linq.Expressions.Expression{System.Func{``1,``0,``1}},System.Linq.Expressions.Expression{System.Func{``1,``2}})"]


##### *TResult*

[Missing &lt;typeparam name="TResult"/> documentation for "M:System.Linq.AsyncQueryable.Aggregate``3(System.Linq.IAsyncQueryable{``0},``1,System.Linq.Expressions.Expression{System.Func{``1,``0,``1}},System.Linq.Expressions.Expression{System.Func{``1,``2}})"]


#### Return Value
Type: [Task][6]&lt;**TResult**>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncQueryable.Aggregate``3(System.Linq.IAsyncQueryable{``0},``1,System.Linq.Expressions.Expression{System.Func{``1,``0,``1}},System.Linq.Expressions.Expression{System.Func{``1,``2}})"]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IAsyncQueryable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][7] or [Extension Methods (C# Programming Guide)][8].

See Also
--------

#### Reference
[AsyncQueryable Class][9]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: ../IAsyncQueryable_1/README.md
[3]: http://msdn.microsoft.com/en-us/library/bb335710
[4]: http://msdn.microsoft.com/en-us/library/bb534647
[5]: http://msdn.microsoft.com/en-us/library/bb549151
[6]: http://msdn.microsoft.com/en-us/library/dd321424
[7]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[8]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[9]: README.md