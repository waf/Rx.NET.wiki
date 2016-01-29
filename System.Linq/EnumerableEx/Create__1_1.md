EnumerableEx.Create&lt;TResult> Method (Func&lt;IEnumerator&lt;TResult>>)
=========================================================================
Creates an enumerable sequence based on an enumerator factory function.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static IEnumerable<TResult> Create<TResult>(
	Func<IEnumerator<TResult>> getEnumerator
)

```

#### Parameters

##### *getEnumerator*
Type: [System.Func][2]&lt;[IEnumerator][3]&lt;**TResult**>>  
Enumerator factory function.

#### Type Parameters

##### *TResult*
Result sequence element type.

#### Return Value
Type: [IEnumerable][4]&lt;**TResult**>  
Sequence that will invoke the enumerator factory upon a call to GetEnumerator.

See Also
--------

#### Reference
[EnumerableEx Class][5]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb534960
[3]: http://msdn.microsoft.com/en-us/library/78dfe2yb
[4]: http://msdn.microsoft.com/en-us/library/9eekhta0
[5]: README.md