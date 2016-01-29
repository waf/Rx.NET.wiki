AsyncEnumerator.MoveNext&lt;T> Method
=====================================
Advances the enumerator to the next element in the sequence, returning the result asynchronously.

**Namespace:** [System.Collections.Generic][1]  
**Assembly:** System.Interactive.Async (in System.Interactive.Async.dll)

Syntax
------

```csharp
public static Task<bool> MoveNext<T>(
	this IAsyncEnumerator<T> enumerator
)

```

#### Parameters

##### *enumerator*
Type: [System.Collections.Generic.IAsyncEnumerator][2]&lt;**T**>  

[Missing &lt;param name="enumerator"/> documentation for "M:System.Collections.Generic.AsyncEnumerator.MoveNext``1(System.Collections.Generic.IAsyncEnumerator{``0})"]


#### Type Parameters

##### *T*

[Missing &lt;typeparam name="T"/> documentation for "M:System.Collections.Generic.AsyncEnumerator.MoveNext``1(System.Collections.Generic.IAsyncEnumerator{``0})"]


#### Return Value
Type: [Task][3]&lt;[Boolean][4]>  
 Task containing the result of the operation: true if the enumerator was successfully advanced to the next element; false if the enumerator has passed the end of the sequence. 
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IAsyncEnumerator][2]&lt;**T**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][5] or [Extension Methods (C# Programming Guide)][6].

See Also
--------

#### Reference
[AsyncEnumerator Class][7]  
[System.Collections.Generic Namespace][1]  

[1]: ../README.md
[2]: ../IAsyncEnumerator_1/README.md
[3]: http://msdn.microsoft.com/en-us/library/dd321424
[4]: http://msdn.microsoft.com/en-us/library/a28wyd50
[5]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[6]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[7]: README.md