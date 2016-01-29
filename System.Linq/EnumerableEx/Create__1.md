EnumerableEx.Create&lt;T> Method (Action&lt;IYielder&lt;T>>)
============================================================
Creates an enumerable sequence based on an asynchronous method that provides a yielder.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static IEnumerable<T> Create<T>(
	Action<IYielder<T>> create
)

```

#### Parameters

##### *create*
Type: [System.Action][2]&lt;[IYielder][3]&lt;**T**>>  
Delegate implementing an asynchronous method that can use the specified yielder to yield return values.

#### Type Parameters

##### *T*
Result sequence element type.

#### Return Value
Type: [IEnumerable][4]&lt;**T**>  
Sequence that will use the asynchronous method to obtain its elements.

See Also
--------

#### Reference
[EnumerableEx Class][5]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/018hxwa8
[3]: ../IYielder_1/README.md
[4]: http://msdn.microsoft.com/en-us/library/9eekhta0
[5]: README.md