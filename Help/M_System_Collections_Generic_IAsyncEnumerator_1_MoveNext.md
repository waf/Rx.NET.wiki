# IAsyncEnumerator(*T*).MoveNext Method 
 

Advances the enumerator to the next element in the sequence, returning the result asynchronously.

**Namespace:**&nbsp;<a href="N_System_Collections_Generic">System.Collections.Generic</a><br />**Assembly:**&nbsp;System.Interactive.Async (in System.Interactive.Async.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
Task<bool> MoveNext(
	CancellationToken cancellationToken
)
```


#### Parameters
&nbsp;<dl><dt>cancellationToken</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />Cancellation token that can be used to cancel the operation.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />Task containing the result of the operation: true if the enumerator was successfully advanced to the next element; false if the enumerator has passed the end of the sequence.

## See Also


#### Reference
<a href="T_System_Collections_Generic_IAsyncEnumerator_1">IAsyncEnumerator(T) Interface</a><br /><a href="N_System_Collections_Generic">System.Collections.Generic Namespace</a><br />