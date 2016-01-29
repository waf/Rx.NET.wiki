# EnumerableEx.Generate(*TState*, *TResult*) Method 
 

Generates a sequence by mimicking a for loop.

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive (in System.Interactive.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IEnumerable<TResult> Generate<TState, TResult>(
	TState initialState,
	Func<TState, bool> condition,
	Func<TState, TState> iterate,
	Func<TState, TResult> resultSelector
)

```


#### Parameters
&nbsp;<dl><dt>initialState</dt><dd>Type: *TState*<br />Initial state of the generator loop.</dd><dt>condition</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TState*, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />Loop condition.</dd><dt>iterate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TState*, *TState*)<br />State update function to run after every iteration of the generator loop.</dd><dt>resultSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TState*, *TResult*)<br />Result selector to compute resulting sequence elements.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TState</dt><dd>State type.</dd><dt>TResult</dt><dd>Result sequence element type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TResult*)<br />Sequence obtained by running the generator loop, yielding computed elements.

## See Also


#### Reference
<a href="T_System_Linq_EnumerableEx">EnumerableEx Class</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />