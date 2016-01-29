EnumerableEx.SelectMany&lt;TSource, TOther> Method
==================================================
Projects each element of a sequence to an given sequence and flattens the resulting sequences into one sequence.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static IEnumerable<TOther> SelectMany<TSource, TOther>(
	this IEnumerable<TSource> source,
	IEnumerable<TOther> other
)

```

#### Parameters

##### *source*
Type: [System.Collections.Generic.IEnumerable][2]&lt;**TSource**>  
A sequence of values to project.

##### *other*
Type: [System.Collections.Generic.IEnumerable][2]&lt;**TOther**>  
Inner sequence each source sequenec element is projected onto.

#### Type Parameters

##### *TSource*
First source sequence element type.

##### *TOther*
Second source sequence element type.

#### Return Value
Type: [IEnumerable][2]&lt;**TOther**>  
Sequence flattening the sequences that result from projecting elements in the source sequence.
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