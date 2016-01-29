QueryableEx.For&lt;TSource, TResult> Method (IQueryProvider, IEnumerable&lt;TSource>, Expression&lt;Func&lt;TSource, IEnumerable&lt;TResult>>>)
===============================================================================================================================================
Generates a sequence by enumerating a source sequence, mapping its elements on result sequences, and concatenating those sequences.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Providers (in System.Interactive.Providers.dll)

Syntax
------

```csharp
public static IQueryable<TResult> For<TSource, TResult>(
	this IQueryProvider provider,
	IEnumerable<TSource> source,
	Expression<Func<TSource, IEnumerable<TResult>>> resultSelector
)

```

#### Parameters

##### *provider*
Type: [System.Linq.IQueryProvider][2]  
Query provider.

##### *source*
Type: [System.Collections.Generic.IEnumerable][3]&lt;**TSource**>  
Source sequence.

##### *resultSelector*
Type: [System.Linq.Expressions.Expression][4]&lt;[Func][5]&lt;**TSource**, [IEnumerable][3]&lt;**TResult**>>>  
Result selector to evaluate for each iteration over the source.

#### Type Parameters

##### *TSource*
Source sequence element type.

##### *TResult*
Result sequence element type.

#### Return Value
Type: [IQueryable][6]&lt;**TResult**>  
Sequence concatenating the inner sequences that result from evaluating the result selector on elements from the source.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IQueryProvider][2]. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][7] or [Extension Methods (C# Programming Guide)][8].

See Also
--------

#### Reference
[QueryableEx Class][9]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb535034
[3]: http://msdn.microsoft.com/en-us/library/9eekhta0
[4]: http://msdn.microsoft.com/en-us/library/bb335710
[5]: http://msdn.microsoft.com/en-us/library/bb549151
[6]: http://msdn.microsoft.com/en-us/library/bb351562
[7]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[8]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[9]: README.md