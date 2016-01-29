QueryableEx.Concat&lt;TSource> Method (IQueryProvider, IEnumerable&lt;TSource>[])
=================================================================================
Concatenates the input sequences.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Providers (in System.Interactive.Providers.dll)

Syntax
------

```csharp
public static IQueryable<TSource> Concat<TSource>(
	this IQueryProvider provider,
	params IEnumerable<TSource>[] sources
)

```

#### Parameters

##### *provider*
Type: [System.Linq.IQueryProvider][2]  
Query provider.

##### *sources*
Type: [System.Collections.Generic.IEnumerable][3]&lt;**TSource**>[]  
Source sequences.

#### Type Parameters

##### *TSource*
Source sequence element type.

#### Return Value
Type: [IQueryable][4]&lt;**TSource**>  
Sequence with the elements of the source sequences concatenated.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IQueryProvider][2]. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][5] or [Extension Methods (C# Programming Guide)][6].

See Also
--------

#### Reference
[QueryableEx Class][7]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb535034
[3]: http://msdn.microsoft.com/en-us/library/9eekhta0
[4]: http://msdn.microsoft.com/en-us/library/bb351562
[5]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[6]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[7]: README.md