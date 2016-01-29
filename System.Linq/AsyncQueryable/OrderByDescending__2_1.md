AsyncQueryable.OrderByDescending&lt;TSource, TKey> Method (IAsyncQueryable&lt;TSource>, Expression&lt;Func&lt;TSource, TKey>>, IComparer&lt;TKey>)
==================================================================================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncQueryable.OrderByDescending``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IComparer{``1})"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll)

Syntax
------

```csharp
public static IOrderedAsyncQueryable<TSource> OrderByDescending<TSource, TKey>(
	this IAsyncQueryable<TSource> source,
	Expression<Func<TSource, TKey>> keySelector,
	IComparer<TKey> comparer
)

```

#### Parameters

##### *source*
Type: [System.Linq.IAsyncQueryable][2]&lt;**TSource**>  

[Missing &lt;param name="source"/> documentation for "M:System.Linq.AsyncQueryable.OrderByDescending``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IComparer{``1})"]


##### *keySelector*
Type: [System.Linq.Expressions.Expression][3]&lt;[Func][4]&lt;**TSource**, **TKey**>>  

[Missing &lt;param name="keySelector"/> documentation for "M:System.Linq.AsyncQueryable.OrderByDescending``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IComparer{``1})"]


##### *comparer*
Type: [System.Collections.Generic.IComparer][5]&lt;**TKey**>  

[Missing &lt;param name="comparer"/> documentation for "M:System.Linq.AsyncQueryable.OrderByDescending``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IComparer{``1})"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.AsyncQueryable.OrderByDescending``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IComparer{``1})"]


##### *TKey*

[Missing &lt;typeparam name="TKey"/> documentation for "M:System.Linq.AsyncQueryable.OrderByDescending``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IComparer{``1})"]


#### Return Value
Type: [IOrderedAsyncQueryable][6]&lt;**TSource**>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncQueryable.OrderByDescending``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IComparer{``1})"]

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
[4]: http://msdn.microsoft.com/en-us/library/bb549151
[5]: http://msdn.microsoft.com/en-us/library/8ehhxeaf
[6]: ../IOrderedAsyncQueryable_1/README.md
[7]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[8]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[9]: README.md