IAsyncEnumerator&lt;T>.MoveNext Method
======================================
Advances the enumerator to the next element in the sequence, returning the result asynchronously.

**Namespace:** [System.Collections.Generic][1]  
**Assembly:** System.Interactive.Async (in System.Interactive.Async.dll)

Syntax
------

```csharp
Task<bool> MoveNext(
	CancellationToken cancellationToken
)
```

#### Parameters

##### *cancellationToken*
Type: [System.Threading.CancellationToken][2]  
Cancellation token that can be used to cancel the operation.

#### Return Value
Type: [Task][3]&lt;[Boolean][4]>  
 Task containing the result of the operation: true if the enumerator was successfully advanced to the next element; false if the enumerator has passed the end of the sequence. 

See Also
--------

#### Reference
[IAsyncEnumerator&lt;T> Interface][5]  
[System.Collections.Generic Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/dd384802
[3]: http://msdn.microsoft.com/en-us/library/dd321424
[4]: http://msdn.microsoft.com/en-us/library/a28wyd50
[5]: README.md