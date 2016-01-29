EnumerableEx.Repeat&lt;TResult> Method (TResult, Int32)
=======================================================
Generates a sequence that contains one repeated value.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static IEnumerable<TResult> Repeat<TResult>(
	TResult element,
	int count
)

```

#### Parameters

##### *element*
Type: **TResult**  
The value to be repeated.

##### *count*
Type: [System.Int32][2]  
The number of times to repeat the value in the generated sequence.

#### Type Parameters

##### *TResult*
Result sequence element type.

#### Return Value
Type: [IEnumerable][3]&lt;**TResult**>  
Sequence that contains a repeated value.

See Also
--------

#### Reference
[EnumerableEx Class][4]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/td2s409d
[3]: http://msdn.microsoft.com/en-us/library/9eekhta0
[4]: README.md