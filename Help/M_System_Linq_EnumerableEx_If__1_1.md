# EnumerableEx.If(*TResult*) Method (Func(Boolean), IEnumerable(*TResult*), IEnumerable(*TResult*))
 

Returns an enumerable sequence based on the evaluation result of the given condition.

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive (in System.Interactive.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IEnumerable<TResult> If<TResult>(
	Func<bool> condition,
	IEnumerable<TResult> thenSource,
	IEnumerable<TResult> elseSource
)

```


#### Parameters
&nbsp;<dl><dt>condition</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">System.Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />Condition to evaluate.</dd><dt>thenSource</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*TResult*)<br />Sequence to return in case the condition evaluates true.</dd><dt>elseSource</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*TResult*)<br />Sequence to return in case the condition evaluates false.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TResult</dt><dd>Result sequence element type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TResult*)<br />Either of the two input sequences based on the result of evaluating the condition.

## See Also


#### Reference
<a href="T_System_Linq_EnumerableEx">EnumerableEx Class</a><br /><a href="Overload_System_Linq_EnumerableEx_If">If Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />