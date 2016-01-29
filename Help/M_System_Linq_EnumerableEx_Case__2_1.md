# EnumerableEx.Case(*TValue*, *TResult*) Method (Func(*TValue*), IDictionary(*TValue*, IEnumerable(*TResult*)), IEnumerable(*TResult*))
 

Returns a sequence from a dictionary based on the result of evaluating a selector function, also specifying a default sequence.

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive (in System.Interactive.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IEnumerable<TResult> Case<TValue, TResult>(
	Func<TValue> selector,
	IDictionary<TValue, IEnumerable<TResult>> sources,
	IEnumerable<TResult> defaultSource
)

```


#### Parameters
&nbsp;<dl><dt>selector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">System.Func</a>(*TValue*)<br />Selector function used to pick a sequence from the given sources.</dd><dt>sources</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">System.Collections.Generic.IDictionary</a>(*TValue*, <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TResult*))<br />Dictionary mapping selector values onto resulting sequences.</dd><dt>defaultSource</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*TResult*)<br />Default sequence to return in case there's no corresponding source for the computed selector value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TValue</dt><dd>Type of the selector value.</dd><dt>TResult</dt><dd>Result sequence element type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TResult*)<br />The source sequence corresponding with the evaluated selector value; otherwise, the default source.

## See Also


#### Reference
<a href="T_System_Linq_EnumerableEx">EnumerableEx Class</a><br /><a href="Overload_System_Linq_EnumerableEx_Case">Case Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />