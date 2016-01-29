IAsyncQueryProvider.ExecuteAsync&lt;TResult> Method
===================================================
Executes an expression tree representing a computation over asynchronous enumerable sequences.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll)

Syntax
------

```csharp
Task<TResult> ExecuteAsync<TResult>(
	Expression expression,
	CancellationToken token
)

```

#### Parameters

##### *expression*
Type: [System.Linq.Expressions.Expression][2]  
The expression tree to evaluate.

##### *token*
Type: [System.Threading.CancellationToken][3]  
Cancellation token used to cancel the evaluation.

#### Type Parameters

##### *TResult*
The type of the result of evaluating the expression tree.

#### Return Value
Type: [Task][4]&lt;**TResult**>  
Task representing the result of evaluating the specified expression tree.

See Also
--------

#### Reference
[IAsyncQueryProvider Interface][5]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb356138
[3]: http://msdn.microsoft.com/en-us/library/dd384802
[4]: http://msdn.microsoft.com/en-us/library/dd321424
[5]: README.md