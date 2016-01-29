# EnumerableEx.Repeat(*TResult*) Method (*TResult*, Int32)
 

Generates a sequence that contains one repeated value.

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive (in System.Interactive.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IEnumerable<TResult> Repeat<TResult>(
	TResult element,
	int count
)

```


#### Parameters
&nbsp;<dl><dt>element</dt><dd>Type: *TResult*<br />The value to be repeated.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of times to repeat the value in the generated sequence.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TResult</dt><dd>Result sequence element type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TResult*)<br />Sequence that contains a repeated value.

## See Also


#### Reference
<a href="T_System_Linq_EnumerableEx">EnumerableEx Class</a><br /><a href="Overload_System_Linq_EnumerableEx_Repeat">Repeat Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />