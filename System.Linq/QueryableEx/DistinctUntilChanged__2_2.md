QueryableEx.DistinctUntilChanged&lt;TSource, TKey> Method (IQueryable&lt;TSource>, Expression&lt;Func&lt;TSource, TKey>>)
=========================================================================================================================
Returns consecutive distinct elements based on a key value by using the specified equality comparer to compare key values.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Providers (in System.Interactive.Providers.dll)

Syntax
------

```csharp
public static IQueryable<TSource> DistinctUntilChanged<TSource, TKey>(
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
Key selector.

#### Type Parameters

##### *TSource*
Source sequence element type.

##### *TKey*
Key type.

#### Return Value
Type: [IQueryable][2]&lt;**TSource**>  
Sequence without adjacent non-distinct elements.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IQueryable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][5] or [Extension Methods (C# Programming Guide)][6].

See Also
--------

#### Reference
[QueryableEx Class][7]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb351562
[3]: http://msdn.microsoft.com/en-us/library/bb335710
[4]: http://msdn.microsoft.com/en-us/library/bb549151
[5]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[6]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[7]: README.md