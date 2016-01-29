AsyncQueryable.Average&lt;TSource> Method (IAsyncQueryable&lt;TSource>, Expression&lt;Func&lt;TSource, Nullable&lt;Decimal>>>)
==============================================================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncQueryable.Average``1(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Nullable{System.Decimal}}})"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll)

Syntax
------

```csharp
public static Task<Nullable<decimal>> Average<TSource>(
	this IAsyncQueryable<TSource> source,
	Expression<Func<TSource, Nullable<decimal>>> selector
)

```

#### Parameters

##### *source*
Type: [System.Linq.IAsyncQueryable][2]&lt;**TSource**>  

[Missing &lt;param name="source"/> documentation for "M:System.Linq.AsyncQueryable.Average``1(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Nullable{System.Decimal}}})"]


##### *selector*
Type: [System.Linq.Expressions.Expression][3]&lt;[Func][4]&lt;**TSource**, [Nullable][5]&lt;[Decimal][6]>>>  

[Missing &lt;param name="selector"/> documentation for "M:System.Linq.AsyncQueryable.Average``1(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Nullable{System.Decimal}}})"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.AsyncQueryable.Average``1(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Nullable{System.Decimal}}})"]


#### Return Value
Type: [Task][7]&lt;[Nullable][5]&lt;[Decimal][6]>>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncQueryable.Average``1(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Nullable{System.Decimal}}})"]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IAsyncQueryable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][8] or [Extension Methods (C# Programming Guide)][9].

See Also
--------

#### Reference
[AsyncQueryable Class][10]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: ../IAsyncQueryable_1/README.md
[3]: http://msdn.microsoft.com/en-us/library/bb335710
[4]: http://msdn.microsoft.com/en-us/library/bb549151
[5]: http://msdn.microsoft.com/en-us/library/b3h38hb0
[6]: http://msdn.microsoft.com/en-us/library/1k2e8atx
[7]: http://msdn.microsoft.com/en-us/library/dd321424
[8]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[9]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[10]: README.md