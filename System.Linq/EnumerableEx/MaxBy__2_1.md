EnumerableEx.MaxBy&lt;TSource, TKey> Method (IEnumerable&lt;TSource>, Func&lt;TSource, TKey>, IComparer&lt;TKey>)
=================================================================================================================
Returns the elements with the minimum key value by using the specified comparer to compare key values.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static IList<TSource> MaxBy<TSource, TKey>(
	this IEnumerable<TSource> source,
	Func<TSource, TKey> keySelector,
	IComparer<TKey> comparer
)

```

#### Parameters

##### *source*
Type: [System.Collections.Generic.IEnumerable][2]&lt;**TSource**>  
Source sequence.

##### *keySelector*
Type: [System.Func][3]&lt;**TSource**, **TKey**>  
Key selector used to extract the key for each element in the sequence.

##### *comparer*
Type: [System.Collections.Generic.IComparer][4]&lt;**TKey**>  
Comparer used to determine the maximum key value.

#### Type Parameters

##### *TSource*
Source sequence element type.

##### *TKey*
Key type.

#### Return Value
Type: [IList][5]&lt;**TSource**>  
List with the elements that share the same maximum key value.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IEnumerable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][6] or [Extension Methods (C# Programming Guide)][7].

See Also
--------

#### Reference
[EnumerableEx Class][8]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/9eekhta0
[3]: http://msdn.microsoft.com/en-us/library/bb549151
[4]: http://msdn.microsoft.com/en-us/library/8ehhxeaf
[5]: http://msdn.microsoft.com/en-us/library/5y536ey6
[6]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[7]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[8]: README.md