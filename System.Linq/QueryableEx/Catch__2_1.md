QueryableEx.Catch&lt;TSource, TException> Method (IQueryable&lt;TSource>, Expression&lt;Func&lt;TException, IEnumerable&lt;TSource>>>)
======================================================================================================================================
Creates a sequence that corresponds to the source sequence, concatenating it with the sequence resulting from calling an exception handler function in case of an error.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Providers (in System.Interactive.Providers.dll)

Syntax
------

```csharp
public static IQueryable<TSource> Catch<TSource, TException>(
	this IQueryable<TSource> source,
	Expression<Func<TException, IEnumerable<TSource>>> handler
)
where TException : Exception

```

#### Parameters

##### *source*
Type: [System.Linq.IQueryable][2]&lt;**TSource**>  
Source sequence.

##### *handler*
Type: [System.Linq.Expressions.Expression][3]&lt;[Func][4]&lt;**TException**, [IEnumerable][5]&lt;**TSource**>>>  
Handler to invoke when an exception of the specified type occurs.

#### Type Parameters

##### *TSource*
Source sequence element type.

##### *TException*
Exception type to catch.

#### Return Value
Type: [IQueryable][2]&lt;**TSource**>  
Source sequence, concatenated with an exception handler result sequence in case of an error.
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