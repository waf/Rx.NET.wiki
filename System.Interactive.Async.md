
# System.Interactive.Async


### M:System.Collections.Generic.AsyncEnumerator.MoveNext``1(System.Collections.Generic.IAsyncEnumerator{``0})

Advances the enumerator to the next element in the sequence, returning the result asynchronously.


#### Returns

 Task containing the result of the operation: true if the enumerator was successfully advanced to the next element; false if the enumerator has passed the end of the sequence. 


## T:System.Collections.Generic.IAsyncEnumerable`1

Asynchronous version of the IEnumerable<T> interface, allowing elements of the enumerable sequence to be retrieved asynchronously.


### M:System.Collections.Generic.IAsyncEnumerable`1.GetEnumerator

Gets an asynchronous enumerator over the sequence.


#### Returns

Enumerator for asynchronous enumeration over the sequence.


## T:System.Collections.Generic.IAsyncEnumerator`1

Asynchronous version of the IEnumerator<T> interface, allowing elements to be retrieved asynchronously.


### P:System.Collections.Generic.IAsyncEnumerator`1.Current

Gets the current element in the iteration.


### M:System.Collections.Generic.IAsyncEnumerator`1.MoveNext(cancellationToken)

Advances the enumerator to the next element in the sequence, returning the result asynchronously.

| Name | Description |
| ---- | ----------- |
| cancellationToken | *System.Threading.CancellationToken*<br>Cancellation token that can be used to cancel the operation. |


#### Returns

 Task containing the result of the operation: true if the enumerator was successfully advanced to the next element; false if the enumerator has passed the end of the sequence. 

