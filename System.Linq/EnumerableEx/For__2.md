EnumerableEx.For&lt;TSource, TResult> Method
============================================
Generates a sequence by enumerating a source sequence, mapping its elements on result sequences, and concatenating those sequences.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static IEnumerable<TResult> For<TSource, TResult>(
	IEnumerable<TSource> source,
	Func<TSource, IEnumerable<TResult>> resultSelector
)

```

#### Parameters

##### *source*
Type: [System.Collections.Generic.IEnumerable][2]&lt;**TSource**>  
Source sequence.

##### *resultSelector*
Type: [System.Func][3]&lt;**TSource**, [IEnumerable][2]&lt;**TResult**>>  
Result selector to evaluate for each iteration over the source.

#### Type Parameters

##### *TSource*
Source sequence element type.

##### *TResult*
Result sequence element type.

#### Return Value
Type: [IEnumerable][2]&lt;**TResult**>  
Sequence concatenating the inner sequences that result from evaluating the result selector on elements from the source.

See Also
--------

#### Reference
[EnumerableEx Class][4]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/9eekhta0
[3]: http://msdn.microsoft.com/en-us/library/bb549151
[4]: README.md