AsyncQueryable.ToDictionary&lt;TSource, TKey, TElement> Method (IAsyncQueryable&lt;TSource>, Expression&lt;Func&lt;TSource, TKey>>, Expression&lt;Func&lt;TSource, TElement>>, IEqualityComparer&lt;TKey>, CancellationToken)
=============================================================================================================================================================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncQueryable.ToDictionary``3(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll)

Syntax
------

```csharp
public static Task<Dictionary<TKey, TElement>> ToDictionary<TSource, TKey, TElement>(
	this IAsyncQueryable<TSource> source,
	Expression<Func<TSource, TKey>> keySelector,
	Expression<Func<TSource, TElement>> elementSelector,
	IEqualityComparer<TKey> comparer,
	CancellationToken cancellationToken
)

```

#### Parameters

##### *source*
Type: [System.Linq.IAsyncQueryable][2]&lt;**TSource**>  

[Missing &lt;param name="source"/> documentation for "M:System.Linq.AsyncQueryable.ToDictionary``3(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"]


##### *keySelector*
Type: [System.Linq.Expressions.Expression][3]&lt;[Func][4]&lt;**TSource**, **TKey**>>  

[Missing &lt;param name="keySelector"/> documentation for "M:System.Linq.AsyncQueryable.ToDictionary``3(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"]


##### *elementSelector*
Type: [System.Linq.Expressions.Expression][3]&lt;[Func][4]&lt;**TSource**, **TElement**>>  

[Missing &lt;param name="elementSelector"/> documentation for "M:System.Linq.AsyncQueryable.ToDictionary``3(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"]


##### *comparer*
Type: [System.Collections.Generic.IEqualityComparer][5]&lt;**TKey**>  

[Missing &lt;param name="comparer"/> documentation for "M:System.Linq.AsyncQueryable.ToDictionary``3(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"]


##### *cancellationToken*
Type: [System.Threading.CancellationToken][6]  

[Missing &lt;param name="cancellationToken"/> documentation for "M:System.Linq.AsyncQueryable.ToDictionary``3(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.AsyncQueryable.ToDictionary``3(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"]


##### *TKey*

[Missing &lt;typeparam name="TKey"/> documentation for "M:System.Linq.AsyncQueryable.ToDictionary``3(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"]


##### *TElement*

[Missing &lt;typeparam name="TElement"/> documentation for "M:System.Linq.AsyncQueryable.ToDictionary``3(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"]


#### Return Value
Type: [Task][7]&lt;[Dictionary][8]&lt;**TKey**, **TElement**>>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncQueryable.ToDictionary``3(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IAsyncQueryable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][9] or [Extension Methods (C# Programming Guide)][10].

See Also
--------

#### Reference
[AsyncQueryable Class][11]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: ../IAsyncQueryable_1/README.md
[3]: http://msdn.microsoft.com/en-us/library/bb335710
[4]: http://msdn.microsoft.com/en-us/library/bb549151
[5]: http://msdn.microsoft.com/en-us/library/ms132151
[6]: http://msdn.microsoft.com/en-us/library/dd384802
[7]: http://msdn.microsoft.com/en-us/library/dd321424
[8]: http://msdn.microsoft.com/en-us/library/xfhwa508
[9]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[10]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[11]: README.md