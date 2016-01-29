EnumerableEx.Case&lt;TValue, TResult> Method (Func&lt;TValue>, IDictionary&lt;TValue, IEnumerable&lt;TResult>>, IEnumerable&lt;TResult>)
========================================================================================================================================
Returns a sequence from a dictionary based on the result of evaluating a selector function, also specifying a default sequence.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static IEnumerable<TResult> Case<TValue, TResult>(
	Func<TValue> selector,
	IDictionary<TValue, IEnumerable<TResult>> sources,
	IEnumerable<TResult> defaultSource
)

```

#### Parameters

##### *selector*
Type: [System.Func][2]&lt;**TValue**>  
Selector function used to pick a sequence from the given sources.

##### *sources*
Type: [System.Collections.Generic.IDictionary][3]&lt;**TValue**, [IEnumerable][4]&lt;**TResult**>>  
Dictionary mapping selector values onto resulting sequences.

##### *defaultSource*
Type: [System.Collections.Generic.IEnumerable][4]&lt;**TResult**>  
Default sequence to return in case there's no corresponding source for the computed selector value.

#### Type Parameters

##### *TValue*
Type of the selector value.

##### *TResult*
Result sequence element type.

#### Return Value
Type: [IEnumerable][4]&lt;**TResult**>  
The source sequence corresponding with the evaluated selector value; otherwise, the default source.

See Also
--------

#### Reference
[EnumerableEx Class][5]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb534960
[3]: http://msdn.microsoft.com/en-us/library/s4ys34ea
[4]: http://msdn.microsoft.com/en-us/library/9eekhta0
[5]: README.md