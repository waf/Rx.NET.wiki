EnumerableEx.Repeat&lt;TResult> Method (TResult)
================================================
Generates a sequence by repeating the given value infinitely.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static IEnumerable<TResult> Repeat<TResult>(
	TResult value
)

```

#### Parameters

##### *value*
Type: **TResult**  
Value to repreat in the resulting sequence.

#### Type Parameters

##### *TResult*
Result sequence element type.

#### Return Value
Type: [IEnumerable][2]&lt;**TResult**>  
Sequence repeating the given value infinitely.

See Also
--------

#### Reference
[EnumerableEx Class][3]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/9eekhta0
[3]: README.md