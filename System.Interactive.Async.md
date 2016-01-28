#System.Interactive.Async


##Collections.Generic.IAsyncEnumerable`1
            
Asynchronous version of the IEnumerable<T> interface, allowing elements of the enumerable sequence to be retrieved asynchronously.
            Element type.
        
###Methods


####GetEnumerator
Gets an asynchronous enumerator over the sequence.
> #####Return value
> Enumerator for asynchronous enumeration over the sequence.

##Collections.Generic.IAsyncEnumerator`1
            
Asynchronous version of the IEnumerator<T> interface, allowing elements to be retrieved asynchronously.
            Element type.
        
###Properties

####Current
Gets the current element in the iteration.
###Methods


####MoveNext(System.Threading.CancellationToken)
Advances the enumerator to the next element in the sequence, returning the result asynchronously.
> #####Parameters
> **cancellationToken:** Cancellation token that can be used to cancel the operation.

> #####Return value
> Task containing the result of the operation: true if the enumerator was successfully advanced to the next element; false if the enumerator has passed the end of the sequence.