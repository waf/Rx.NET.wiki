EnumerableEx.DistinctUntilChanged&lt;TSource> Method (IEnumerable&lt;TSource>)
==============================================================================
Returns consecutive distinct elements by using the default equality comparer to compare values.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static IEnumerable<TSource> DistinctUntilChanged<TSource>(
	this IEnumerable<TSource> source
)

```

#### Parameters

##### *source*
Type: [System.Collections.Generic.IEnumerable][2]&lt;**TSource**>  
Source sequence.

#### Type Parameters

##### *TSource*
Source sequence element type.

#### Return Value
Type: [IEnumerable][2]&lt;**TSource**>  
Sequence without adjacent non-distinct elements.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IEnumerable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][3] or [Extension Methods (C# Programming Guide)][4].

See Also
--------

#### Reference
[EnumerableEx Class][5]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/9eekhta0
[3]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[4]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[5]: README.md