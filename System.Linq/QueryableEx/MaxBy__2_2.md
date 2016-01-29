QueryableEx.MaxBy&lt;TSource, TKey> Method (IQueryable&lt;TSource>, Expression&lt;Func&lt;TSource, TKey>>)
==========================================================================================================
Returns the elements with the maximum key value by using the default comparer to compare key values.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Providers (in System.Interactive.Providers.dll)

Syntax
------

```csharp
public static IList<TSource> MaxBy<TSource, TKey>(
	this IQueryable<TSource> source,
	Expression<Func<TSource, TKey>> keySelector
)

```

#### Parameters

##### *source*
Type: [System.Linq.IQueryable][2]&lt;**TSource**>  
Source sequence.

##### *keySelector*
Type: [System.Linq.Expressions.Expression][3]&lt;[Func][4]&lt;**TSource**, **TKey**>>  
Key selector used to extract the key for each element in the sequence.

#### Type Parameters

##### *TSource*
Source sequence element type.

##### *TKey*
Key type.

#### Return Value
Type: [IList][5]&lt;**TSource**>  
List with the elements that share the same maximum key value.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IQueryable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][6] or [Extension Methods (C# Programming Guide)][7].

See Also
--------

#### Reference
[QueryableEx Class][8]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb351562
[3]: http://msdn.microsoft.com/en-us/library/bb335710
[4]: http://msdn.microsoft.com/en-us/library/bb549151
[5]: http://msdn.microsoft.com/en-us/library/5y536ey6
[6]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[7]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[8]: README.md