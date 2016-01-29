# QueryableEx.Repeat(*TResult*) Method (IQueryProvider, *TResult*)
 

Generates a sequence by repeating the given value infinitely.

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive.Providers (in System.Interactive.Providers.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IEnumerable<TResult> Repeat<TResult>(
	this IQueryProvider provider,
	TResult value
)

```


#### Parameters
&nbsp;<dl><dt>provider</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb535034" target="_blank">System.Linq.IQueryProvider</a><br />Query provider.</dd><dt>value</dt><dd>Type: *TResult*<br />Value to repreat in the resulting sequence.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TResult</dt><dd>Result sequence element type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TResult*)<br />Sequence repeating the given value infinitely.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bb535034" target="_blank">IQueryProvider</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_System_Linq_QueryableEx">QueryableEx Class</a><br /><a href="Overload_System_Linq_QueryableEx_Repeat">Repeat Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />