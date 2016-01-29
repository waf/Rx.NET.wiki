EnumerableEx.OnErrorResumeNext&lt;TSource> Method (IEnumerable&lt;TSource>[])
=============================================================================
Creates a sequence that concatenates the given sequences, regardless of whether an error occurs in any of the sequences.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static IEnumerable<TSource> OnErrorResumeNext<TSource>(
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
Sequence concatenating the elements of the given sequences, ignoring errors.

See Also
--------

#### Reference
[EnumerableEx Class][3]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/9eekhta0
[3]: README.md