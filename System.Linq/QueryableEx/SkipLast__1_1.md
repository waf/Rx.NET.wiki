QueryableEx.SkipLast&lt;TSource> Method (IQueryable&lt;TSource>, Int32)
=======================================================================
Bypasses a specified number of contiguous elements from the end of the sequence and returns the remaining elements.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Providers (in System.Interactive.Providers.dll)

Syntax
------

```csharp
public static IQueryable<TSource> SkipLast<TSource>(
	this IQueryable<TSource> source,
	int count
)

```

#### Parameters

##### *source*
Type: [System.Linq.IQueryable][2]&lt;**TSource**>  
Source sequence.

##### *count*
Type: [System.Int32][3]  
The number of elements to skip from the end of the sequence before returning the remaining elements.

#### Type Parameters

##### *TSource*
Source sequence element type.

#### Return Value
Type: [IQueryable][2]&lt;**TSource**>  
Sequence bypassing the specified number of elements counting from the end of the source sequence.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IQueryable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][4] or [Extension Methods (C# Programming Guide)][5].

See Also
--------

#### Reference
[QueryableEx Class][6]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb351562
[3]: http://msdn.microsoft.com/en-us/library/td2s409d
[4]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[5]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[6]: README.md