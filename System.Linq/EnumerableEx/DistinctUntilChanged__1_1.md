EnumerableEx.DistinctUntilChanged&lt;TSource> Method (IEnumerable&lt;TSource>, IEqualityComparer&lt;TSource>)
=============================================================================================================
Returns consecutive distinct elements by using the specified equality comparer to compare values.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static IEnumerable<TSource> DistinctUntilChanged<TSource>(
	this IEnumerable<TSource> source,
	IEqualityComparer<TSource> comparer
)

```

#### Parameters

##### *source*
Type: [System.Collections.Generic.IEnumerable][2]&lt;**TSource**>  
Source sequence.

##### *comparer*
Type: [System.Collections.Generic.IEqualityComparer][3]&lt;**TSource**>  
Comparer used to compare values.

#### Type Parameters

##### *TSource*
Source sequence element type.

#### Return Value
Type: [IEnumerable][2]&lt;**TSource**>  
Sequence without adjacent non-distinct elements.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IEnumerable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][4] or [Extension Methods (C# Programming Guide)][5].

See Also
--------

#### Reference
[EnumerableEx Class][6]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/9eekhta0
[3]: http://msdn.microsoft.com/en-us/library/ms132151
[4]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[5]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[6]: README.md