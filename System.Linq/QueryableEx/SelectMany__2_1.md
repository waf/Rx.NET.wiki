QueryableEx.SelectMany&lt;TSource, TOther> Method (IQueryable&lt;TSource>, IEnumerable&lt;TOther>)
==================================================================================================
Projects each element of a sequence to an given sequence and flattens the resulting sequences into one sequence.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Providers (in System.Interactive.Providers.dll)

Syntax
------

```csharp
public static IQueryable<TOther> SelectMany<TSource, TOther>(
	this IQueryable<TSource> source,
	IEnumerable<TOther> other
)

```

#### Parameters

##### *source*
Type: [System.Linq.IQueryable][2]&lt;**TSource**>  
A sequence of values to project.

##### *other*
Type: [System.Collections.Generic.IEnumerable][3]&lt;**TOther**>  
Inner sequence each source sequenec element is projected onto.

#### Type Parameters

##### *TSource*
First source sequence element type.

##### *TOther*
Second source sequence element type.

#### Return Value
Type: [IQueryable][2]&lt;**TOther**>  
Sequence flattening the sequences that result from projecting elements in the source sequence.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IQueryable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][4] or [Extension Methods (C# Programming Guide)][5].

See Also
--------

#### Reference
[QueryableEx Class][6]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb351562
[3]: http://msdn.microsoft.com/en-us/library/9eekhta0
[4]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[5]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[6]: README.md