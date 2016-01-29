EnumerableEx.Defer&lt;TResult> Method
=====================================
Creates an enumerable sequence based on an enumerable factory function.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static IEnumerable<TResult> Defer<TResult>(
	Func<IEnumerable<TResult>> enumerableFactory
)

```

#### Parameters

##### *enumerableFactory*
Type: [System.Func][2]&lt;[IEnumerable][3]&lt;**TResult**>>  
Enumerable factory function.

#### Type Parameters

##### *TResult*
Result sequence element type.

#### Return Value
Type: [IEnumerable][3]&lt;**TResult**>  
Sequence that will invoke the enumerable factory upon a call to GetEnumerator.

See Also
--------

#### Reference
[EnumerableEx Class][4]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb534960
[3]: http://msdn.microsoft.com/en-us/library/9eekhta0
[4]: README.md