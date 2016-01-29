QueryableEx.Min&lt;TSource> Method (IQueryable&lt;TSource>, IComparer&lt;TSource>)
==================================================================================
Returns the minimum value in the enumerable sequence by using the specified comparer to compare values.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Providers (in System.Interactive.Providers.dll)

Syntax
------

```csharp
public static TSource Min<TSource>(
	this IQueryable<TSource> source,
	IComparer<TSource> comparer
)

```

#### Parameters

##### *source*
Type: [System.Linq.IQueryable][2]&lt;**TSource**>  
Source sequence.

##### *comparer*
Type: [System.Collections.Generic.IComparer][3]&lt;**TSource**>  
Comparer used to determine the minimum value.

#### Type Parameters

##### *TSource*
Source sequence element type.

#### Return Value
Type: **TSource**  
Minimum value in the sequence.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IQueryable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][4] or [Extension Methods (C# Programming Guide)][5].

See Also
--------

#### Reference
[QueryableEx Class][6]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb351562
[3]: http://msdn.microsoft.com/en-us/library/8ehhxeaf
[4]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[5]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[6]: README.md