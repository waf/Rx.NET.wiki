QueryableEx.Buffer&lt;TSource> Method (IQueryable&lt;TSource>, Int32, Int32)
============================================================================
Generates a sequence of buffers over the source sequence, with specified length and possible overlap.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Providers (in System.Interactive.Providers.dll)

Syntax
------

```csharp
public static IQueryable<IList<TSource>> Buffer<TSource>(
	this IQueryable<TSource> source,
	int count,
	int skip
)

```

#### Parameters

##### *source*
Type: [System.Linq.IQueryable][2]&lt;**TSource**>  
Source sequence.

##### *count*
Type: [System.Int32][3]  
Number of elements for allocated buffers.

##### *skip*
Type: [System.Int32][3]  
Number of elements to skip between the start of consecutive buffers.

#### Type Parameters

##### *TSource*
Source sequence element type.

#### Return Value
Type: [IQueryable][2]&lt;[IList][4]&lt;**TSource**>>  
Sequence of buffers containing source sequence elements.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IQueryable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][5] or [Extension Methods (C# Programming Guide)][6].

See Also
--------

#### Reference
[QueryableEx Class][7]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb351562
[3]: http://msdn.microsoft.com/en-us/library/td2s409d
[4]: http://msdn.microsoft.com/en-us/library/5y536ey6
[5]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[6]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[7]: README.md