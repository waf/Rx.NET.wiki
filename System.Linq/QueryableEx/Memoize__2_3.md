QueryableEx.Memoize&lt;TSource, TResult> Method (IQueryable&lt;TSource>, Expression&lt;Func&lt;IEnumerable&lt;TSource>, IEnumerable&lt;TResult>>>)
==================================================================================================================================================
Memoizes the source sequence within a selector function where each enumerator can get access to all of the sequence's elements without causing multiple enumerations over the source.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Providers (in System.Interactive.Providers.dll)

Syntax
------

```csharp
public static IQueryable<TResult> Memoize<TSource, TResult>(
	this IQueryable<TSource> source,
	Expression<Func<IEnumerable<TSource>, IEnumerable<TResult>>> selector
)

```

#### Parameters

##### *source*
Type: [System.Linq.IQueryable][2]&lt;**TSource**>  
Source sequence.

##### *selector*
Type: [System.Linq.Expressions.Expression][3]&lt;[Func][4]&lt;[IEnumerable][5]&lt;**TSource**>, [IEnumerable][5]&lt;**TResult**>>>  
Selector function with memoized access to the source sequence for each enumerator.

#### Type Parameters

##### *TSource*
Source sequence element type.

##### *TResult*
Result sequence element type.

#### Return Value
Type: [IQueryable][2]&lt;**TResult**>  
Sequence resulting from applying the selector function to the memoized view over the source sequence.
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
[5]: http://msdn.microsoft.com/en-us/library/9eekhta0
[6]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[7]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[8]: README.md