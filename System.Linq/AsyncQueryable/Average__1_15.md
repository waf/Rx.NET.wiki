AsyncQueryable.Average&lt;TSource> Method (IAsyncQueryable&lt;TSource>, Expression&lt;Func&lt;TSource, Nullable&lt;Int64>>>, CancellationToken)
===============================================================================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncQueryable.Average``1(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Nullable{System.Int64}}},System.Threading.CancellationToken)"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll)

Syntax
------

```csharp
public static Task<Nullable<double>> Average<TSource>(
	this IAsyncQueryable<TSource> source,
	Expression<Func<TSource, Nullable<long>>> selector,
	CancellationToken cancellationToken
)

```

#### Parameters

##### *source*
Type: [System.Linq.IAsyncQueryable][2]&lt;**TSource**>  

[Missing &lt;param name="source"/> documentation for "M:System.Linq.AsyncQueryable.Average``1(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Nullable{System.Int64}}},System.Threading.CancellationToken)"]


##### *selector*
Type: [System.Linq.Expressions.Expression][3]&lt;[Func][4]&lt;**TSource**, [Nullable][5]&lt;[Int64][6]>>>  

[Missing &lt;param name="selector"/> documentation for "M:System.Linq.AsyncQueryable.Average``1(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Nullable{System.Int64}}},System.Threading.CancellationToken)"]


##### *cancellationToken*
Type: [System.Threading.CancellationToken][7]  

[Missing &lt;param name="cancellationToken"/> documentation for "M:System.Linq.AsyncQueryable.Average``1(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Nullable{System.Int64}}},System.Threading.CancellationToken)"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.AsyncQueryable.Average``1(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Nullable{System.Int64}}},System.Threading.CancellationToken)"]


#### Return Value
Type: [Task][8]&lt;[Nullable][5]&lt;[Double][9]>>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncQueryable.Average``1(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Nullable{System.Int64}}},System.Threading.CancellationToken)"]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IAsyncQueryable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][10] or [Extension Methods (C# Programming Guide)][11].

See Also
--------

#### Reference
[AsyncQueryable Class][12]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: ../IAsyncQueryable_1/README.md
[3]: http://msdn.microsoft.com/en-us/library/bb335710
[4]: http://msdn.microsoft.com/en-us/library/bb549151
[5]: http://msdn.microsoft.com/en-us/library/b3h38hb0
[6]: http://msdn.microsoft.com/en-us/library/6yy583ek
[7]: http://msdn.microsoft.com/en-us/library/dd384802
[8]: http://msdn.microsoft.com/en-us/library/dd321424
[9]: http://msdn.microsoft.com/en-us/library/643eft0t
[10]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[11]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[12]: README.md