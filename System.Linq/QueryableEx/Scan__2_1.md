QueryableEx.Scan&lt;TSource, TAccumulate> Method (IQueryable&lt;TSource>, TAccumulate, Expression&lt;Func&lt;TAccumulate, TSource, TAccumulate>>)
=================================================================================================================================================
Generates a sequence of accumulated values by scanning the source sequence and applying an accumulator function.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Providers (in System.Interactive.Providers.dll)

Syntax
------

```csharp
public static IQueryable<TAccumulate> Scan<TSource, TAccumulate>(
	this IQueryable<TSource> source,
	TAccumulate seed,
	Expression<Func<TAccumulate, TSource, TAccumulate>> accumulator
)

```

#### Parameters

##### *source*
Type: [System.Linq.IQueryable][2]&lt;**TSource**>  
Source sequence.

##### *seed*
Type: **TAccumulate**  
Accumulator seed value.

##### *accumulator*
Type: [System.Linq.Expressions.Expression][3]&lt;[Func][4]&lt;**TAccumulate**, **TSource**, **TAccumulate**>>  
Accumulation function to apply to the current accumulation value and each element of the sequence.

#### Type Parameters

##### *TSource*
Source sequence element type.

##### *TAccumulate*
Accumulation type.

#### Return Value
Type: [IQueryable][2]&lt;**TAccumulate**>  
Sequence with all intermediate accumulation values resulting from scanning the sequence.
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
[4]: http://msdn.microsoft.com/en-us/library/bb534647
[5]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[6]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[7]: README.md