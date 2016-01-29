EnumerableEx.Catch&lt;TSource> Method (IEnumerable&lt;TSource>[])
=================================================================
Creates a sequence by concatenating source sequences until a source sequence completes successfully.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static IEnumerable<TSource> Catch<TSource>(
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
Sequence that continues to concatenate source sequences while errors occur.

See Also
--------

#### Reference
[EnumerableEx Class][3]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/9eekhta0
[3]: README.md