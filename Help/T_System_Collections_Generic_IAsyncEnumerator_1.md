# IAsyncEnumerator(*T*) Interface
 

Asynchronous version of the IEnumerator<T> interface, allowing elements to be retrieved asynchronously.

**Namespace:**&nbsp;<a href="N_System_Collections_Generic">System.Collections.Generic</a><br />**Assembly:**&nbsp;System.Interactive.Async (in System.Interactive.Async.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public interface IAsyncEnumerator<out T> : IDisposable

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Element type.</dd></dl>&nbsp;
The IAsyncEnumerator(T) type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_System_Collections_Generic_IAsyncEnumerator_1_Current">Current</a></td><td>
Gets the current element in the iteration.</td></tr></table>&nbsp;
<a href="#iasyncenumerator(*t*)-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_System_Collections_Generic_IAsyncEnumerator_1_MoveNext">MoveNext</a></td><td>
Advances the enumerator to the next element in the sequence, returning the result asynchronously.</td></tr></table>&nbsp;
<a href="#iasyncenumerator(*t*)-interface">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Collections_Generic_AsyncEnumerator_MoveNext__1">MoveNext(T)</a></td><td>
Advances the enumerator to the next element in the sequence, returning the result asynchronously.
 (Defined by <a href="T_System_Collections_Generic_AsyncEnumerator">AsyncEnumerator</a>.)</td></tr></table>&nbsp;
<a href="#iasyncenumerator(*t*)-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_System_Collections_Generic">System.Collections.Generic Namespace</a><br />