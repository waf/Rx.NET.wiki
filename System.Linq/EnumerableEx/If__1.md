EnumerableEx.If&lt;TResult> Method (Func&lt;Boolean>, IEnumerable&lt;TResult>)
==============================================================================
Returns an enumerable sequence if the evaluation result of the given condition is true, otherwise returns an empty sequence.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static IEnumerable<TResult> If<TResult>(
	Func<bool> condition,
	IEnumerable<TResult> thenSource
)

```

#### Parameters

##### *condition*
Type: [System.Func][2]&lt;[Boolean][3]>  
Condition to evaluate.

##### *thenSource*
Type: [System.Collections.Generic.IEnumerable][4]&lt;**TResult**>  
Sequence to return in case the condition evaluates true.

#### Type Parameters

##### *TResult*
Result sequence element type.

#### Return Value
Type: [IEnumerable][4]&lt;**TResult**>  
The given input sequence if the condition evaluates true; otherwise, an empty sequence.

See Also
--------

#### Reference
[EnumerableEx Class][5]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb534960
[3]: http://msdn.microsoft.com/en-us/library/a28wyd50
[4]: http://msdn.microsoft.com/en-us/library/9eekhta0
[5]: README.md