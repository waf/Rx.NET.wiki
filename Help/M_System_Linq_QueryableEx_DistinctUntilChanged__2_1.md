# QueryableEx.DistinctUntilChanged(*TSource*, *TKey*) Method (IEnumerable(*TSource*), Func(*TSource*, *TKey*), IEqualityComparer(*TKey*))
 

\[Missing <summary> documentation for "M:System.Linq.QueryableEx.DistinctUntilChanged``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1},System.Collections.Generic.IEqualityComparer{``1})"\]

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive.Providers (in System.Interactive.Providers.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IEnumerable<TSource> DistinctUntilChanged<TSource, TKey>(
	IEnumerable<TSource> source,
	Func<TSource, TKey> keySelector,
	IEqualityComparer<TKey> comparer
)

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*TSource*)<br />\[Missing <param name="source"/> documentation for "M:System.Linq.QueryableEx.DistinctUntilChanged``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1},System.Collections.Generic.IEqualityComparer{``1})"\]</dd><dt>keySelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TSource*, *TKey*)<br />\[Missing <param name="keySelector"/> documentation for "M:System.Linq.QueryableEx.DistinctUntilChanged``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1},System.Collections.Generic.IEqualityComparer{``1})"\]</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(*TKey*)<br />\[Missing <param name="comparer"/> documentation for "M:System.Linq.QueryableEx.DistinctUntilChanged``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1},System.Collections.Generic.IEqualityComparer{``1})"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>\[Missing <typeparam name="TSource"/> documentation for "M:System.Linq.QueryableEx.DistinctUntilChanged``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1},System.Collections.Generic.IEqualityComparer{``1})"\]</dd><dt>TKey</dt><dd>\[Missing <typeparam name="TKey"/> documentation for "M:System.Linq.QueryableEx.DistinctUntilChanged``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1},System.Collections.Generic.IEqualityComparer{``1})"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TSource*)<br />\[Missing <returns> documentation for "M:System.Linq.QueryableEx.DistinctUntilChanged``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1},System.Collections.Generic.IEqualityComparer{``1})"\]

## See Also


#### Reference
<a href="T_System_Linq_QueryableEx">QueryableEx Class</a><br /><a href="Overload_System_Linq_QueryableEx_DistinctUntilChanged">DistinctUntilChanged Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />