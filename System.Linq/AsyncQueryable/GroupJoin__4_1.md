AsyncQueryable.GroupJoin&lt;TOuter, TInner, TKey, TResult> Method (IAsyncQueryable&lt;TOuter>, IAsyncEnumerable&lt;TInner>, Expression&lt;Func&lt;TOuter, TKey>>, Expression&lt;Func&lt;TInner, TKey>>, Expression&lt;Func&lt;TOuter, IAsyncEnumerable&lt;TInner>, TResult>>, IEqualityComparer&lt;TKey>)
=========================================================================================================================================================================================================================================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncQueryable.GroupJoin``4(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3}},System.Collections.Generic.IEqualityComparer{``2})"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll)

Syntax
------

```csharp
public static IAsyncQueryable<TResult> GroupJoin<TOuter, TInner, TKey, TResult>(
	this IAsyncQueryable<TOuter> outer,
	IAsyncEnumerable<TInner> inner,
	Expression<Func<TOuter, TKey>> outerKeySelector,
	Expression<Func<TInner, TKey>> innerKeySelector,
	Expression<Func<TOuter, IAsyncEnumerable<TInner>, TResult>> resultSelector,
	IEqualityComparer<TKey> comparer
)

```

#### Parameters

##### *outer*
Type: [System.Linq.IAsyncQueryable][2]&lt;**TOuter**>  

[Missing &lt;param name="outer"/> documentation for "M:System.Linq.AsyncQueryable.GroupJoin``4(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3}},System.Collections.Generic.IEqualityComparer{``2})"]


##### *inner*
Type: [System.Collections.Generic.IAsyncEnumerable][3]&lt;**TInner**>  

[Missing &lt;param name="inner"/> documentation for "M:System.Linq.AsyncQueryable.GroupJoin``4(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3}},System.Collections.Generic.IEqualityComparer{``2})"]


##### *outerKeySelector*
Type: [System.Linq.Expressions.Expression][4]&lt;[Func][5]&lt;**TOuter**, **TKey**>>  

[Missing &lt;param name="outerKeySelector"/> documentation for "M:System.Linq.AsyncQueryable.GroupJoin``4(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3}},System.Collections.Generic.IEqualityComparer{``2})"]


##### *innerKeySelector*
Type: [System.Linq.Expressions.Expression][4]&lt;[Func][5]&lt;**TInner**, **TKey**>>  

[Missing &lt;param name="innerKeySelector"/> documentation for "M:System.Linq.AsyncQueryable.GroupJoin``4(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3}},System.Collections.Generic.IEqualityComparer{``2})"]


##### *resultSelector*
Type: [System.Linq.Expressions.Expression][4]&lt;[Func][6]&lt;**TOuter**, [IAsyncEnumerable][3]&lt;**TInner**>, **TResult**>>  

[Missing &lt;param name="resultSelector"/> documentation for "M:System.Linq.AsyncQueryable.GroupJoin``4(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3}},System.Collections.Generic.IEqualityComparer{``2})"]


##### *comparer*
Type: [System.Collections.Generic.IEqualityComparer][7]&lt;**TKey**>  

[Missing &lt;param name="comparer"/> documentation for "M:System.Linq.AsyncQueryable.GroupJoin``4(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3}},System.Collections.Generic.IEqualityComparer{``2})"]


#### Type Parameters

##### *TOuter*

[Missing &lt;typeparam name="TOuter"/> documentation for "M:System.Linq.AsyncQueryable.GroupJoin``4(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3}},System.Collections.Generic.IEqualityComparer{``2})"]


##### *TInner*

[Missing &lt;typeparam name="TInner"/> documentation for "M:System.Linq.AsyncQueryable.GroupJoin``4(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3}},System.Collections.Generic.IEqualityComparer{``2})"]


##### *TKey*

[Missing &lt;typeparam name="TKey"/> documentation for "M:System.Linq.AsyncQueryable.GroupJoin``4(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3}},System.Collections.Generic.IEqualityComparer{``2})"]


##### *TResult*

[Missing &lt;typeparam name="TResult"/> documentation for "M:System.Linq.AsyncQueryable.GroupJoin``4(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3}},System.Collections.Generic.IEqualityComparer{``2})"]


#### Return Value
Type: [IAsyncQueryable][2]&lt;**TResult**>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncQueryable.GroupJoin``4(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3}},System.Collections.Generic.IEqualityComparer{``2})"]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IAsyncQueryable][2]&lt;**TOuter**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][8] or [Extension Methods (C# Programming Guide)][9].

See Also
--------

#### Reference
[AsyncQueryable Class][10]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: ../IAsyncQueryable_1/README.md
[3]: ../../System.Collections.Generic/IAsyncEnumerable_1/README.md
[4]: http://msdn.microsoft.com/en-us/library/bb335710
[5]: http://msdn.microsoft.com/en-us/library/bb549151
[6]: http://msdn.microsoft.com/en-us/library/bb534647
[7]: http://msdn.microsoft.com/en-us/library/ms132151
[8]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[9]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[10]: README.md