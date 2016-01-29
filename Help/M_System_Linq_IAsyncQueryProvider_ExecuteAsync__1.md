# IAsyncQueryProvider.ExecuteAsync(*TResult*) Method 
 

Executes an expression tree representing a computation over asynchronous enumerable sequences.

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
Task<TResult> ExecuteAsync<TResult>(
	Expression expression,
	CancellationToken token
)

```


#### Parameters
&nbsp;<dl><dt>expression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb356138" target="_blank">System.Linq.Expressions.Expression</a><br />The expression tree to evaluate.</dd><dt>token</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />Cancellation token used to cancel the evaluation.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TResult</dt><dd>The type of the result of evaluating the expression tree.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(*TResult*)<br />Task representing the result of evaluating the specified expression tree.

## See Also


#### Reference
<a href="T_System_Linq_IAsyncQueryProvider">IAsyncQueryProvider Interface</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />