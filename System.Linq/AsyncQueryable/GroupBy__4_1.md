AsyncQueryable.GroupBy&lt;TSource, TKey, TElement, TResult> Method (IAsyncQueryable&lt;TSource>, Expression&lt;Func&lt;TSource, TKey>>, Expression&lt;Func&lt;TSource, TElement>>, Expression&lt;Func&lt;TKey, IAsyncEnumerable&lt;TElement>, TResult>>, IEqualityComparer&lt;TKey>)
====================================================================================================================================================================================================================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncQueryable.GroupBy``4(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``2},``3}},System.Collections.Generic.IEqualityComparer{``1})"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll)

Syntax
------

```csharp
public static IAsyncQueryable<TResult> GroupBy<TSource, TKey, TElement, TResult>(
	this IAsyncQueryable<TSource> source,
	Expression<Func<TSource, TKey>> keySelector,
	Expression<Func<TSource, TElement>> elementSelector,
	Expression<Func<TKey, IAsyncEnumerable<TElement>, TResult>> resultSelector,
	IEqualityComparer<TKey> comparer
)

```

#### Parameters

##### *source*
Type: [System.Linq.IAsyncQueryable][2]&lt;**TSource**>  

[Missing &lt;param name="source"/> documentation for "M:System.Linq.AsyncQueryable.GroupBy``4(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``2},``3}},System.Collections.Generic.IEqualityComparer{``1})"]


##### *keySelector*
Type: [System.Linq.Expressions.Expression][3]&lt;[Func][4]&lt;**TSource**, **TKey**>>  

[Missing &lt;param name="keySelector"/> documentation for "M:System.Linq.AsyncQueryable.GroupBy``4(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``2},``3}},System.Collections.Generic.IEqualityComparer{``1})"]


##### *elementSelector*
Type: [System.Linq.Expressions.Expression][3]&lt;[Func][4]&lt;**TSource**, **TElement**>>  

[Missing &lt;param name="elementSelector"/> documentation for "M:System.Linq.AsyncQueryable.GroupBy``4(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``2},``3}},System.Collections.Generic.IEqualityComparer{``1})"]


##### *resultSelector*
Type: [System.Linq.Expressions.Expression][3]&lt;[Func][5]&lt;**TKey**, [IAsyncEnumerable][6]&lt;**TElement**>, **TResult**>>  

[Missing &lt;param name="resultSelector"/> documentation for "M:System.Linq.AsyncQueryable.GroupBy``4(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``2},``3}},System.Collections.Generic.IEqualityComparer{``1})"]


##### *comparer*
Type: [System.Collections.Generic.IEqualityComparer][7]&lt;**TKey**>  

[Missing &lt;param name="comparer"/> documentation for "M:System.Linq.AsyncQueryable.GroupBy``4(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``2},``3}},System.Collections.Generic.IEqualityComparer{``1})"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.AsyncQueryable.GroupBy``4(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``2},``3}},System.Collections.Generic.IEqualityComparer{``1})"]


##### *TKey*

[Missing &lt;typeparam name="TKey"/> documentation for "M:System.Linq.AsyncQueryable.GroupBy``4(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``2},``3}},System.Collections.Generic.IEqualityComparer{``1})"]


##### *TElement*

[Missing &lt;typeparam name="TElement"/> documentation for "M:System.Linq.AsyncQueryable.GroupBy``4(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``2},``3}},System.Collections.Generic.IEqualityComparer{``1})"]


##### *TResult*

[Missing &lt;typeparam name="TResult"/> documentation for "M:System.Linq.AsyncQueryable.GroupBy``4(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``2},``3}},System.Collections.Generic.IEqualityComparer{``1})"]


#### Return Value
Type: [IAsyncQueryable][2]&lt;**TResult**>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncQueryable.GroupBy``4(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``2},``3}},System.Collections.Generic.IEqualityComparer{``1})"]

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
[5]: http://msdn.microsoft.com/en-us/library/bb534647
[6]: ../../System.Collections.Generic/IAsyncEnumerable_1/README.md
[7]: http://msdn.microsoft.com/en-us/library/ms132151
[8]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[9]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[10]: README.md