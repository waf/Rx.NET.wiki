# AsyncEnumerator.MoveNext(*T*) Method 
 

Advances the enumerator to the next element in the sequence, returning the result asynchronously.

**Namespace:**&nbsp;<a href="N_System_Collections_Generic">System.Collections.Generic</a><br />**Assembly:**&nbsp;System.Interactive.Async (in System.Interactive.Async.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static Task<bool> MoveNext<T>(
	this IAsyncEnumerator<T> enumerator
)

```


#### Parameters
&nbsp;<dl><dt>enumerator</dt><dd>Type: <a href="T_System_Collections_Generic_IAsyncEnumerator_1">System.Collections.Generic.IAsyncEnumerator</a>(*T*)<br />\[Missing <param name="enumerator"/> documentation for "M:System.Collections.Generic.AsyncEnumerator.MoveNext``1(System.Collections.Generic.IAsyncEnumerator{``0})"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:System.Collections.Generic.AsyncEnumerator.MoveNext``1(System.Collections.Generic.IAsyncEnumerator{``0})"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />Task containing the result of the operation: true if the enumerator was successfully advanced to the next element; false if the enumerator has passed the end of the sequence.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_System_Collections_Generic_IAsyncEnumerator_1">IAsyncEnumerator</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_System_Collections_Generic_AsyncEnumerator">AsyncEnumerator Class</a><br /><a href="N_System_Collections_Generic">System.Collections.Generic Namespace</a><br />