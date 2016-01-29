# EnumerableEx.Create(*TResult*) Method (Func(IEnumerator(*TResult*)))
 

Creates an enumerable sequence based on an enumerator factory function.

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive (in System.Interactive.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IEnumerable<TResult> Create<TResult>(
	Func<IEnumerator<TResult>> getEnumerator
)

```


#### Parameters
&nbsp;<dl><dt>getEnumerator</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">System.Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/78dfe2yb" target="_blank">IEnumerator</a>(*TResult*))<br />Enumerator factory function.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TResult</dt><dd>Result sequence element type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TResult*)<br />Sequence that will invoke the enumerator factory upon a call to GetEnumerator.

## See Also


#### Reference
<a href="T_System_Linq_EnumerableEx">EnumerableEx Class</a><br /><a href="Overload_System_Linq_EnumerableEx_Create">Create Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />