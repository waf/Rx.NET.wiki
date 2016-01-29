# AsyncQueryable.MinBy(*TSource*, *TKey*) Method (IAsyncQueryable(*TSource*), Expression(Func(*TSource*, *TKey*)), IComparer(*TKey*), CancellationToken)
 

\[Missing <summary> documentation for "M:System.Linq.AsyncQueryable.MinBy``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IComparer{``1},System.Threading.CancellationToken)"\]

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static Task<IList<TSource>> MinBy<TSource, TKey>(
	this IAsyncQueryable<TSource> source,
	Expression<Func<TSource, TKey>> keySelector,
	IComparer<TKey> comparer,
	CancellationToken cancellationToken
)

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_System_Linq_IAsyncQueryable_1">System.Linq.IAsyncQueryable</a>(*TSource*)<br />\[Missing <param name="source"/> documentation for "M:System.Linq.AsyncQueryable.MinBy``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IComparer{``1},System.Threading.CancellationToken)"\]</dd><dt>keySelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(*TSource*, *TKey*))<br />\[Missing <param name="keySelector"/> documentation for "M:System.Linq.AsyncQueryable.MinBy``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IComparer{``1},System.Threading.CancellationToken)"\]</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">System.Collections.Generic.IComparer</a>(*TKey*)<br />\[Missing <param name="comparer"/> documentation for "M:System.Linq.AsyncQueryable.MinBy``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IComparer{``1},System.Threading.CancellationToken)"\]</dd><dt>cancellationToken</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />\[Missing <param name="cancellationToken"/> documentation for "M:System.Linq.AsyncQueryable.MinBy``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IComparer{``1},System.Threading.CancellationToken)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>\[Missing <typeparam name="TSource"/> documentation for "M:System.Linq.AsyncQueryable.MinBy``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IComparer{``1},System.Threading.CancellationToken)"\]</dd><dt>TKey</dt><dd>\[Missing <typeparam name="TKey"/> documentation for "M:System.Linq.AsyncQueryable.MinBy``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IComparer{``1},System.Threading.CancellationToken)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(*TSource*))<br />\[Missing <returns> documentation for "M:System.Linq.AsyncQueryable.MinBy``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IComparer{``1},System.Threading.CancellationToken)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_System_Linq_IAsyncQueryable_1">IAsyncQueryable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_System_Linq_AsyncQueryable">AsyncQueryable Class</a><br /><a href="Overload_System_Linq_AsyncQueryable_MinBy">MinBy Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />