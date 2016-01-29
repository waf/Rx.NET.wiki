EnumerableEx.DistinctUntilChanged&lt;TSource, TKey> Method (IEnumerable&lt;TSource>, Func&lt;TSource, TKey>)
============================================================================================================
Returns consecutive distinct elements based on a key value by using the specified equality comparer to compare key values.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static IEnumerable<TSource> DistinctUntilChanged<TSource, TKey>(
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
Key selector.

#### Type Parameters

##### *TSource*
Source sequence element type.

##### *TKey*
Key type.

#### Return Value
Type: [IEnumerable][2]&lt;**TSource**>  
Sequence without adjacent non-distinct elements.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IEnumerable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][4] or [Extension Methods (C# Programming Guide)][5].

See Also
--------

#### Reference
[EnumerableEx Class][6]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/9eekhta0
[3]: http://msdn.microsoft.com/en-us/library/bb549151
[4]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[5]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[6]: README.md