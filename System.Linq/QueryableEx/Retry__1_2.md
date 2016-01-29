QueryableEx.Retry&lt;TSource> Method (IQueryable&lt;TSource>)
=============================================================
Creates a sequence that retries enumerating the source sequence as long as an error occurs.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Providers (in System.Interactive.Providers.dll)

Syntax
------

```csharp
public static IQueryable<TSource> Retry<TSource>(
	this IQueryable<TSource> source
)

```

#### Parameters

##### *source*
Type: [System.Linq.IQueryable][2]&lt;**TSource**>  
Source sequence.

#### Type Parameters

##### *TSource*
Source sequence element type.

#### Return Value
Type: [IQueryable][2]&lt;**TSource**>  
Sequence concatenating the results of the source sequence as long as an error occurs.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IQueryable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][3] or [Extension Methods (C# Programming Guide)][4].

See Also
--------

#### Reference
[QueryableEx Class][5]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb351562
[3]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[4]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[5]: README.md