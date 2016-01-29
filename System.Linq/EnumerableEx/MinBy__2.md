EnumerableEx.MinBy&lt;TSource, TKey> Method (IEnumerable&lt;TSource>, Func&lt;TSource, TKey>)
=============================================================================================
Returns the elements with the minimum key value by using the default comparer to compare key values.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static IList<TSource> MinBy<TSource, TKey>(
	this IEnumerable<TSource> source,
	Func<TSource, TKey> keySelector
)

```

#### Parameters

##### *source*
Type: [System.Collections.Generic.IEnumerable][2]&lt;**TSource**>  
Source sequence.

##### *keySelector*
Type: [System.Func][3]&lt;**TSource**, **TKey**>  
Key selector used to extract the key for each element in the sequence.

#### Type Parameters

##### *TSource*
Source sequence element type.

##### *TKey*
Key type.

#### Return Value
Type: [IList][4]&lt;**TSource**>  
List with the elements that share the same minimum key value.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IEnumerable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][5] or [Extension Methods (C# Programming Guide)][6].

See Also
--------

#### Reference
[EnumerableEx Class][7]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/9eekhta0
[3]: http://msdn.microsoft.com/en-us/library/bb549151
[4]: http://msdn.microsoft.com/en-us/library/5y536ey6
[5]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[6]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[7]: README.md