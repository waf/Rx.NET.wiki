# AsyncEnumerable.ToDictionary(*TSource*, *TKey*, *TElement*) Method (IAsyncEnumerable(*TSource*), Func(*TSource*, *TKey*), Func(*TSource*, *TElement*), IEqualityComparer(*TKey*), CancellationToken)
 

\[Missing <summary> documentation for "M:System.Linq.AsyncEnumerable.ToDictionary``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"\]

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive.Async (in System.Interactive.Async.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static Task<Dictionary<TKey, TElement>> ToDictionary<TSource, TKey, TElement>(
	this IAsyncEnumerable<TSource> source,
	Func<TSource, TKey> keySelector,
	Func<TSource, TElement> elementSelector,
	IEqualityComparer<TKey> comparer,
	CancellationToken cancellationToken
)

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_System_Collections_Generic_IAsyncEnumerable_1">System.Collections.Generic.IAsyncEnumerable</a>(*TSource*)<br />\[Missing <param name="source"/> documentation for "M:System.Linq.AsyncEnumerable.ToDictionary``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"\]</dd><dt>keySelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TSource*, *TKey*)<br />\[Missing <param name="keySelector"/> documentation for "M:System.Linq.AsyncEnumerable.ToDictionary``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"\]</dd><dt>elementSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TSource*, *TElement*)<br />\[Missing <param name="elementSelector"/> documentation for "M:System.Linq.AsyncEnumerable.ToDictionary``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"\]</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(*TKey*)<br />\[Missing <param name="comparer"/> documentation for "M:System.Linq.AsyncEnumerable.ToDictionary``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"\]</dd><dt>cancellationToken</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />\[Missing <param name="cancellationToken"/> documentation for "M:System.Linq.AsyncEnumerable.ToDictionary``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>\[Missing <typeparam name="TSource"/> documentation for "M:System.Linq.AsyncEnumerable.ToDictionary``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"\]</dd><dt>TKey</dt><dd>\[Missing <typeparam name="TKey"/> documentation for "M:System.Linq.AsyncEnumerable.ToDictionary``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"\]</dd><dt>TElement</dt><dd>\[Missing <typeparam name="TElement"/> documentation for "M:System.Linq.AsyncEnumerable.ToDictionary``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(*TKey*, *TElement*))<br />\[Missing <returns> documentation for "M:System.Linq.AsyncEnumerable.ToDictionary``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,``1},System.Func{``0,``2},System.Collections.Generic.IEqualityComparer{``1},System.Threading.CancellationToken)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_System_Collections_Generic_IAsyncEnumerable_1">IAsyncEnumerable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_System_Linq_AsyncEnumerable">AsyncEnumerable Class</a><br /><a href="Overload_System_Linq_AsyncEnumerable_ToDictionary">ToDictionary Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />