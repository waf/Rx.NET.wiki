# EnumerableEx.Throw(*TResult*) Method 
 

Returns a sequence that throws an exception upon enumeration.

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive (in System.Interactive.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IEnumerable<TResult> Throw<TResult>(
	Exception exception
)

```


#### Parameters
&nbsp;<dl><dt>exception</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />Exception to throw upon enumerating the resulting sequence.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TResult</dt><dd>Result sequence element type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TResult*)<br />Sequence that throws the specified exception upon enumeration.

## See Also


#### Reference
<a href="T_System_Linq_EnumerableEx">EnumerableEx Class</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />