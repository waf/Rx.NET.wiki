EnumerableEx.Concat&lt;TSource> Method (IEnumerable&lt;TSource>[])
==================================================================
Concatenates the input sequences.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static IEnumerable<TSource> Concat<TSource>(
	params IEnumerable<TSource>[] sources
)

```

#### Parameters

##### *sources*
Type: [System.Collections.Generic.IEnumerable][2]&lt;**TSource**>[]  
Source sequences.

#### Type Parameters

##### *TSource*
Source sequence element type.

#### Return Value
Type: [IEnumerable][2]&lt;**TSource**>  
Sequence with the elements of the source sequences concatenated.

See Also
--------

#### Reference
[EnumerableEx Class][3]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/9eekhta0
[3]: README.md