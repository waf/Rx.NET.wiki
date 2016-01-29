# QueryableEx.For(*TSource*, *TResult*) Method (IQueryProvider, IEnumerable(*TSource*), Expression(Func(*TSource*, IEnumerable(*TResult*))))
 

Generates a sequence by enumerating a source sequence, mapping its elements on result sequences, and concatenating those sequences.

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive.Providers (in System.Interactive.Providers.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IQueryable<TResult> For<TSource, TResult>(
	this IQueryProvider provider,
	IEnumerable<TSource> source,
	Expression<Func<TSource, IEnumerable<TResult>>> resultSelector
)

```


#### Parameters
&nbsp;<dl><dt>provider</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb535034" target="_blank">System.Linq.IQueryProvider</a><br />Query provider.</dd><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*TSource*)<br />Source sequence.</dd><dt>resultSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(*TSource*, <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TResult*)))<br />Result selector to evaluate for each iteration over the source.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>Source sequence element type.</dd><dt>TResult</dt><dd>Result sequence element type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb351562" target="_blank">IQueryable</a>(*TResult*)<br />Sequence concatenating the inner sequences that result from evaluating the result selector on elements from the source.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bb535034" target="_blank">IQueryProvider</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_System_Linq_QueryableEx">QueryableEx Class</a><br /><a href="Overload_System_Linq_QueryableEx_For">For Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />