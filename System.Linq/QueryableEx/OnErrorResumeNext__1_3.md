QueryableEx.OnErrorResumeNext&lt;TSource> Method (IQueryable&lt;IEnumerable&lt;TSource>>)
=========================================================================================
Creates a sequence that concatenates the given sequences, regardless of whether an error occurs in any of the sequences.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Providers (in System.Interactive.Providers.dll)

Syntax
------

```csharp
public static IQueryable<TSource> OnErrorResumeNext<TSource>(
	this IQueryable<IEnumerable<TSource>> sources
)

```

#### Parameters

##### *sources*
Type: [System.Linq.IQueryable][2]&lt;[IEnumerable][3]&lt;**TSource**>>  
Source sequences.

#### Type Parameters

##### *TSource*
Source sequence element type.

#### Return Value
Type: [IQueryable][2]&lt;**TSource**>  
Sequence concatenating the elements of the given sequences, ignoring errors.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IQueryable][2]&lt;[IEnumerable][3]&lt;**TSource**>>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][4] or [Extension Methods (C# Programming Guide)][5].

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