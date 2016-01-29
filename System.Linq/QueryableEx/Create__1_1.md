QueryableEx.Create&lt;TResult> Method (IQueryProvider, Expression&lt;Func&lt;IEnumerator&lt;TResult>>>)
=======================================================================================================
Creates an enumerable sequence based on an enumerator factory function.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Providers (in System.Interactive.Providers.dll)

Syntax
------

```csharp
public static IQueryable<TResult> Create<TResult>(
	this IQueryProvider provider,
	Expression<Func<IEnumerator<TResult>>> getEnumerator
)

```

#### Parameters

##### *provider*
Type: [System.Linq.IQueryProvider][2]  
Query provider.

##### *getEnumerator*
Type: [System.Linq.Expressions.Expression][3]&lt;[Func][4]&lt;[IEnumerator][5]&lt;**TResult**>>>  
Enumerator factory function.

#### Type Parameters

##### *TResult*
Result sequence element type.

#### Return Value
Type: [IQueryable][6]&lt;**TResult**>  
Sequence that will invoke the enumerator factory upon a call to GetEnumerator.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IQueryProvider][2]. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][7] or [Extension Methods (C# Programming Guide)][8].

See Also
--------

#### Reference
[QueryableEx Class][9]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb535034
[3]: http://msdn.microsoft.com/en-us/library/bb335710
[4]: http://msdn.microsoft.com/en-us/library/bb534960
[5]: http://msdn.microsoft.com/en-us/library/78dfe2yb
[6]: http://msdn.microsoft.com/en-us/library/bb351562
[7]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[8]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[9]: README.md