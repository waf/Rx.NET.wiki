# QueryableEx.SelectMany(*TSource*, *TOther*) Method (IQueryable(*TSource*), IEnumerable(*TOther*))
 

Projects each element of a sequence to an given sequence and flattens the resulting sequences into one sequence.

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive.Providers (in System.Interactive.Providers.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IQueryable<TOther> SelectMany<TSource, TOther>(
	this IQueryable<TSource> source,
	IEnumerable<TOther> other
)

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb351562" target="_blank">System.Linq.IQueryable</a>(*TSource*)<br />A sequence of values to project.</dd><dt>other</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*TOther*)<br />Inner sequence each source sequenec element is projected onto.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>First source sequence element type.</dd><dt>TOther</dt><dd>Second source sequence element type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb351562" target="_blank">IQueryable</a>(*TOther*)<br />Sequence flattening the sequences that result from projecting elements in the source sequence.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bb351562" target="_blank">IQueryable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_System_Linq_QueryableEx">QueryableEx Class</a><br /><a href="Overload_System_Linq_QueryableEx_SelectMany">SelectMany Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />