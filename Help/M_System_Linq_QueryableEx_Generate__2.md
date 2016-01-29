# QueryableEx.Generate(*TState*, *TResult*) Method (IQueryProvider, *TState*, Expression(Func(*TState*, Boolean)), Expression(Func(*TState*, *TState*)), Expression(Func(*TState*, *TResult*)))
 

Generates a sequence by mimicking a for loop.

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive.Providers (in System.Interactive.Providers.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IQueryable<TResult> Generate<TState, TResult>(
	this IQueryProvider provider,
	TState initialState,
	Expression<Func<TState, bool>> condition,
	Expression<Func<TState, TState>> iterate,
	Expression<Func<TState, TResult>> resultSelector
)

```


#### Parameters
&nbsp;<dl><dt>provider</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb535034" target="_blank">System.Linq.IQueryProvider</a><br />Query provider.</dd><dt>initialState</dt><dd>Type: *TState*<br />Initial state of the generator loop.</dd><dt>condition</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(*TState*, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>))<br />Loop condition.</dd><dt>iterate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(*TState*, *TState*))<br />State update function to run after every iteration of the generator loop.</dd><dt>resultSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(*TState*, *TResult*))<br />Result selector to compute resulting sequence elements.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TState</dt><dd>State type.</dd><dt>TResult</dt><dd>Result sequence element type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb351562" target="_blank">IQueryable</a>(*TResult*)<br />Sequence obtained by running the generator loop, yielding computed elements.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bb535034" target="_blank">IQueryProvider</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_System_Linq_QueryableEx">QueryableEx Class</a><br /><a href="Overload_System_Linq_QueryableEx_Generate">Generate Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />