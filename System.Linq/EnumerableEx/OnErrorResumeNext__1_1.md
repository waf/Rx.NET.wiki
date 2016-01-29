EnumerableEx.OnErrorResumeNext&lt;TSource> Method (IEnumerable&lt;TSource>, IEnumerable&lt;TSource>)
====================================================================================================
Creates a sequence that concatenates both given sequences, regardless of whether an error occurs.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static IEnumerable<TSource> OnErrorResumeNext<TSource>(
	this IEnumerable<TSource> first,
	IEnumerable<TSource> second
)

```

#### Parameters

##### *first*
Type: [System.Collections.Generic.IEnumerable][2]&lt;**TSource**>  
First sequence.

##### *second*
Type: [System.Collections.Generic.IEnumerable][2]&lt;**TSource**>  
Second sequence.

#### Type Parameters

##### *TSource*
Source sequence element type.

#### Return Value
Type: [IEnumerable][2]&lt;**TSource**>  
Sequence concatenating the elements of both sequences, ignoring errors.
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