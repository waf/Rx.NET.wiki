QueryableEx.Generate&lt;TState, TResult> Method (IQueryProvider, TState, Expression&lt;Func&lt;TState, Boolean>>, Expression&lt;Func&lt;TState, TState>>, Expression&lt;Func&lt;TState, TResult>>)
==================================================================================================================================================================================================
Generates a sequence by mimicking a for loop.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Providers (in System.Interactive.Providers.dll)

Syntax
------

```csharp
public static IQueryable<TResult> Generate<TState, TResult>(
	this IQueryProvider provider,
	TState initialState,
	Expression<Func<TState, bool>> condition,
	Expression<Func<TState, TState>> iterate,
	Expression<Func<TState, TResult>> resultSelector
)

```

#### Parameters

##### *provider*
Type: [System.Linq.IQueryProvider][2]  
Query provider.

##### *initialState*
Type: **TState**  
Initial state of the generator loop.

##### *condition*
Type: [System.Linq.Expressions.Expression][3]&lt;[Func][4]&lt;**TState**, [Boolean][5]>>  
Loop condition.

##### *iterate*
Type: [System.Linq.Expressions.Expression][3]&lt;[Func][4]&lt;**TState**, **TState**>>  
State update function to run after every iteration of the generator loop.

##### *resultSelector*
Type: [System.Linq.Expressions.Expression][3]&lt;[Func][4]&lt;**TState**, **TResult**>>  
Result selector to compute resulting sequence elements.

#### Type Parameters

##### *TState*
State type.

##### *TResult*
Result sequence element type.

#### Return Value
Type: [IQueryable][6]&lt;**TResult**>  
Sequence obtained by running the generator loop, yielding computed elements.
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
[4]: http://msdn.microsoft.com/en-us/library/bb549151
[5]: http://msdn.microsoft.com/en-us/library/a28wyd50
[6]: http://msdn.microsoft.com/en-us/library/bb351562
[7]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[8]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[9]: README.md