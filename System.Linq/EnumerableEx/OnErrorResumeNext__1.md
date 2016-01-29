EnumerableEx.OnErrorResumeNext&lt;TSource> Method (IEnumerable&lt;IEnumerable&lt;TSource>>)
===========================================================================================
Creates a sequence that concatenates the given sequences, regardless of whether an error occurs in any of the sequences.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static IEnumerable<TSource> OnErrorResumeNext<TSource>(
	this IEnumerable<IEnumerable<TSource>> sources
)

```

#### Parameters

##### *sources*
Type: [System.Collections.Generic.IEnumerable][2]&lt;[IEnumerable][2]&lt;**TSource**>>  
Source sequences.

#### Type Parameters

##### *TSource*
Source sequence element type.

#### Return Value
Type: [IEnumerable][2]&lt;**TSource**>  
Sequence concatenating the elements of the given sequences, ignoring errors.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IEnumerable][2]&lt;[IEnumerable][2]&lt;**TSource**>>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][3] or [Extension Methods (C# Programming Guide)][4].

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