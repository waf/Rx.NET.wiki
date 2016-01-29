# QueryableEx.Scan(*TSource*, *TAccumulate*) Method (IQueryable(*TSource*), *TAccumulate*, Expression(Func(*TAccumulate*, *TSource*, *TAccumulate*)))
 

Generates a sequence of accumulated values by scanning the source sequence and applying an accumulator function.

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive.Providers (in System.Interactive.Providers.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IQueryable<TAccumulate> Scan<TSource, TAccumulate>(
	this IQueryable<TSource> source,
	TAccumulate seed,
	Expression<Func<TAccumulate, TSource, TAccumulate>> accumulator
)

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb351562" target="_blank">System.Linq.IQueryable</a>(*TSource*)<br />Source sequence.</dd><dt>seed</dt><dd>Type: *TAccumulate*<br />Accumulator seed value.</dd><dt>accumulator</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a>(*TAccumulate*, *TSource*, *TAccumulate*))<br />Accumulation function to apply to the current accumulation value and each element of the sequence.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>Source sequence element type.</dd><dt>TAccumulate</dt><dd>Accumulation type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb351562" target="_blank">IQueryable</a>(*TAccumulate*)<br />Sequence with all intermediate accumulation values resulting from scanning the sequence.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bb351562" target="_blank">IQueryable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_System_Linq_QueryableEx">QueryableEx Class</a><br /><a href="Overload_System_Linq_QueryableEx_Scan">Scan Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />