QueryableEx.MinBy&lt;TSource, TKey> Method (IQueryable&lt;TSource>, Expression&lt;Func&lt;TSource, TKey>>, IComparer&lt;TKey>)
==============================================================================================================================
Returns the elements with the minimum key value by using the specified comparer to compare key values.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Providers (in System.Interactive.Providers.dll)

Syntax
------

```csharp
public static IList<TSource> MinBy<TSource, TKey>(
	this IQueryable<TSource> source,
	Expression<Func<TSource, TKey>> keySelector,
	IComparer<TKey> comparer
)

```

#### Parameters

##### *source*
Type: [System.Linq.IQueryable][2]&lt;**TSource**>  
Source sequence.

##### *keySelector*
Type: [System.Linq.Expressions.Expression][3]&lt;[Func][4]&lt;**TSource**, **TKey**>>  
Key selector used to extract the key for each element in the sequence.

##### *comparer*
Type: [System.Collections.Generic.IComparer][5]&lt;**TKey**>  
Comparer used to determine the minimum key value.

#### Type Parameters

##### *TSource*
Source sequence element type.

##### *TKey*
Key type.

#### Return Value
Type: [IList][6]&lt;**TSource**>  
List with the elements that share the same minimum key value.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IQueryable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][7] or [Extension Methods (C# Programming Guide)][8].

See Also
--------

#### Reference
[QueryableEx Class][9]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb351562
[3]: http://msdn.microsoft.com/en-us/library/bb335710
[4]: http://msdn.microsoft.com/en-us/library/bb549151
[5]: http://msdn.microsoft.com/en-us/library/8ehhxeaf
[6]: http://msdn.microsoft.com/en-us/library/5y536ey6
[7]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[8]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[9]: README.md