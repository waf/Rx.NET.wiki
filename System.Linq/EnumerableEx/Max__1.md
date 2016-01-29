EnumerableEx.Max&lt;TSource> Method
===================================
Returns the maximum value in the enumerable sequence by using the specified comparer to compare values.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static TSource Max<TSource>(
	this IEnumerable<TSource> source,
	IComparer<TSource> comparer
)

```

#### Parameters

##### *source*
Type: [System.Collections.Generic.IEnumerable][2]&lt;**TSource**>  
Source sequence.

##### *comparer*
Type: [System.Collections.Generic.IComparer][3]&lt;**TSource**>  
Comparer used to determine the maximum value.

#### Type Parameters

##### *TSource*
Source sequence element type.

#### Return Value
Type: **TSource**  
Maximum value in the sequence.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IEnumerable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][4] or [Extension Methods (C# Programming Guide)][5].

See Also
--------

#### Reference
[EnumerableEx Class][6]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/9eekhta0
[3]: http://msdn.microsoft.com/en-us/library/8ehhxeaf
[4]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[5]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[6]: README.md