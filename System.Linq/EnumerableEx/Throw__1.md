EnumerableEx.Throw&lt;TResult> Method
=====================================
Returns a sequence that throws an exception upon enumeration.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static IEnumerable<TResult> Throw<TResult>(
	Exception exception
)

```

#### Parameters

##### *exception*
Type: [System.Exception][2]  
Exception to throw upon enumerating the resulting sequence.

#### Type Parameters

##### *TResult*
Result sequence element type.

#### Return Value
Type: [IEnumerable][3]&lt;**TResult**>  
Sequence that throws the specified exception upon enumeration.

See Also
--------

#### Reference
[EnumerableEx Class][4]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/c18k6c59
[3]: http://msdn.microsoft.com/en-us/library/9eekhta0
[4]: README.md