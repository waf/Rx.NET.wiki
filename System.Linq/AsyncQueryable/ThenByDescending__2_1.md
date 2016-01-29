AsyncQueryable.ThenByDescending&lt;TSource, TKey> Method (IOrderedAsyncQueryable&lt;TSource>, Expression&lt;Func&lt;TSource, TKey>>, IComparer&lt;TKey>)
========================================================================================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncQueryable.ThenByDescending``2(System.Linq.IOrderedAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IComparer{``1})"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll)

Syntax
------

```csharp
public static IOrderedAsyncQueryable<TSource> ThenByDescending<TSource, TKey>(
	this IOrderedAsyncQueryable<TSource> source,
	Expression<Func<TSource, TKey>> keySelector,
	IComparer<TKey> comparer
)

```

#### Parameters

##### *source*
Type: [System.Linq.IOrderedAsyncQueryable][2]&lt;**TSource**>  

[Missing &lt;param name="source"/> documentation for "M:System.Linq.AsyncQueryable.ThenByDescending``2(System.Linq.IOrderedAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IComparer{``1})"]


##### *keySelector*
Type: [System.Linq.Expressions.Expression][3]&lt;[Func][4]&lt;**TSource**, **TKey**>>  

[Missing &lt;param name="keySelector"/> documentation for "M:System.Linq.AsyncQueryable.ThenByDescending``2(System.Linq.IOrderedAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IComparer{``1})"]


##### *comparer*
Type: [System.Collections.Generic.IComparer][5]&lt;**TKey**>  

[Missing &lt;param name="comparer"/> documentation for "M:System.Linq.AsyncQueryable.ThenByDescending``2(System.Linq.IOrderedAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IComparer{``1})"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.AsyncQueryable.ThenByDescending``2(System.Linq.IOrderedAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IComparer{``1})"]


##### *TKey*

[Missing &lt;typeparam name="TKey"/> documentation for "M:System.Linq.AsyncQueryable.ThenByDescending``2(System.Linq.IOrderedAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IComparer{``1})"]


#### Return Value
Type: [IOrderedAsyncQueryable][2]&lt;**TSource**>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncQueryable.ThenByDescending``2(System.Linq.IOrderedAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IComparer{``1})"]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IOrderedAsyncQueryable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][6] or [Extension Methods (C# Programming Guide)][7].

See Also
--------

#### Reference
[AsyncQueryable Class][8]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: ../IOrderedAsyncQueryable_1/README.md
[3]: http://msdn.microsoft.com/en-us/library/bb335710
[4]: http://msdn.microsoft.com/en-us/library/bb549151
[5]: http://msdn.microsoft.com/en-us/library/8ehhxeaf
[6]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[7]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[8]: README.md