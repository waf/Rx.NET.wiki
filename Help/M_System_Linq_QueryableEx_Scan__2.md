# QueryableEx.Scan(*TSource*, *TAccumulate*) Method (IEnumerable(*TSource*), *TAccumulate*, Func(*TAccumulate*, *TSource*, *TAccumulate*))
 

\[Missing <summary> documentation for "M:System.Linq.QueryableEx.Scan``2(System.Collections.Generic.IEnumerable{``0},``1,System.Func{``1,``0,``1})"\]

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive.Providers (in System.Interactive.Providers.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IEnumerable<TAccumulate> Scan<TSource, TAccumulate>(
	IEnumerable<TSource> source,
	TAccumulate seed,
	Func<TAccumulate, TSource, TAccumulate> accumulator
)

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*TSource*)<br />\[Missing <param name="source"/> documentation for "M:System.Linq.QueryableEx.Scan``2(System.Collections.Generic.IEnumerable{``0},``1,System.Func{``1,``0,``1})"\]</dd><dt>seed</dt><dd>Type: *TAccumulate*<br />\[Missing <param name="seed"/> documentation for "M:System.Linq.QueryableEx.Scan``2(System.Collections.Generic.IEnumerable{``0},``1,System.Func{``1,``0,``1})"\]</dd><dt>accumulator</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">System.Func</a>(*TAccumulate*, *TSource*, *TAccumulate*)<br />\[Missing <param name="accumulator"/> documentation for "M:System.Linq.QueryableEx.Scan``2(System.Collections.Generic.IEnumerable{``0},``1,System.Func{``1,``0,``1})"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>\[Missing <typeparam name="TSource"/> documentation for "M:System.Linq.QueryableEx.Scan``2(System.Collections.Generic.IEnumerable{``0},``1,System.Func{``1,``0,``1})"\]</dd><dt>TAccumulate</dt><dd>\[Missing <typeparam name="TAccumulate"/> documentation for "M:System.Linq.QueryableEx.Scan``2(System.Collections.Generic.IEnumerable{``0},``1,System.Func{``1,``0,``1})"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TAccumulate*)<br />\[Missing <returns> documentation for "M:System.Linq.QueryableEx.Scan``2(System.Collections.Generic.IEnumerable{``0},``1,System.Func{``1,``0,``1})"\]

## See Also


#### Reference
<a href="T_System_Linq_QueryableEx">QueryableEx Class</a><br /><a href="Overload_System_Linq_QueryableEx_Scan">Scan Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />