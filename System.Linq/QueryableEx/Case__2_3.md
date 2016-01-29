QueryableEx.Case&lt;TValue, TResult> Method (IQueryProvider, Expression&lt;Func&lt;TValue>>, IDictionary&lt;TValue, IEnumerable&lt;TResult>>, IEnumerable&lt;TResult>)
======================================================================================================================================================================
Returns a sequence from a dictionary based on the result of evaluating a selector function, also specifying a default sequence.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Providers (in System.Interactive.Providers.dll)

Syntax
------

```csharp
public static IQueryable<TResult> Case<TValue, TResult>(
	this IQueryProvider provider,
	Expression<Func<TValue>> selector,
	IDictionary<TValue, IEnumerable<TResult>> sources,
	IEnumerable<TResult> defaultSource
)

```

#### Parameters

##### *provider*
Type: [System.Linq.IQueryProvider][2]  
Query provider.

##### *selector*
Type: [System.Linq.Expressions.Expression][3]&lt;[Func][4]&lt;**TValue**>>  
Selector function used to pick a sequence from the given sources.

##### *sources*
Type: [System.Collections.Generic.IDictionary][5]&lt;**TValue**, [IEnumerable][6]&lt;**TResult**>>  
Dictionary mapping selector values onto resulting sequences.

##### *defaultSource*
Type: [System.Collections.Generic.IEnumerable][6]&lt;**TResult**>  
Default sequence to return in case there's no corresponding source for the computed selector value.

#### Type Parameters

##### *TValue*
Type of the selector value.

##### *TResult*
Result sequence element type.

#### Return Value
Type: [IQueryable][7]&lt;**TResult**>  
The source sequence corresponding with the evaluated selector value; otherwise, the default source.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IQueryProvider][2]. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][8] or [Extension Methods (C# Programming Guide)][9].

See Also
--------

#### Reference
[QueryableEx Class][10]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb535034
[3]: http://msdn.microsoft.com/en-us/library/bb335710
[4]: http://msdn.microsoft.com/en-us/library/bb534960
[5]: http://msdn.microsoft.com/en-us/library/s4ys34ea
[6]: http://msdn.microsoft.com/en-us/library/9eekhta0
[7]: http://msdn.microsoft.com/en-us/library/bb351562
[8]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[9]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[10]: README.md