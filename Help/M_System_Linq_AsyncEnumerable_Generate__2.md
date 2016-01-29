# AsyncEnumerable.Generate(*TState*, *TResult*) Method 
 

\[Missing <summary> documentation for "M:System.Linq.AsyncEnumerable.Generate``2(``0,System.Func{``0,System.Boolean},System.Func{``0,``0},System.Func{``0,``1})"\]

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive.Async (in System.Interactive.Async.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IAsyncEnumerable<TResult> Generate<TState, TResult>(
	TState initialState,
	Func<TState, bool> condition,
	Func<TState, TState> iterate,
	Func<TState, TResult> resultSelector
)

```


#### Parameters
&nbsp;<dl><dt>initialState</dt><dd>Type: *TState*<br />\[Missing <param name="initialState"/> documentation for "M:System.Linq.AsyncEnumerable.Generate``2(``0,System.Func{``0,System.Boolean},System.Func{``0,``0},System.Func{``0,``1})"\]</dd><dt>condition</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TState*, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />\[Missing <param name="condition"/> documentation for "M:System.Linq.AsyncEnumerable.Generate``2(``0,System.Func{``0,System.Boolean},System.Func{``0,``0},System.Func{``0,``1})"\]</dd><dt>iterate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TState*, *TState*)<br />\[Missing <param name="iterate"/> documentation for "M:System.Linq.AsyncEnumerable.Generate``2(``0,System.Func{``0,System.Boolean},System.Func{``0,``0},System.Func{``0,``1})"\]</dd><dt>resultSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TState*, *TResult*)<br />\[Missing <param name="resultSelector"/> documentation for "M:System.Linq.AsyncEnumerable.Generate``2(``0,System.Func{``0,System.Boolean},System.Func{``0,``0},System.Func{``0,``1})"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TState</dt><dd>\[Missing <typeparam name="TState"/> documentation for "M:System.Linq.AsyncEnumerable.Generate``2(``0,System.Func{``0,System.Boolean},System.Func{``0,``0},System.Func{``0,``1})"\]</dd><dt>TResult</dt><dd>\[Missing <typeparam name="TResult"/> documentation for "M:System.Linq.AsyncEnumerable.Generate``2(``0,System.Func{``0,System.Boolean},System.Func{``0,``0},System.Func{``0,``1})"\]</dd></dl>

#### Return Value
Type: <a href="T_System_Collections_Generic_IAsyncEnumerable_1">IAsyncEnumerable</a>(*TResult*)<br />\[Missing <returns> documentation for "M:System.Linq.AsyncEnumerable.Generate``2(``0,System.Func{``0,System.Boolean},System.Func{``0,``0},System.Func{``0,``1})"\]

## See Also


#### Reference
<a href="T_System_Linq_AsyncEnumerable">AsyncEnumerable Class</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />