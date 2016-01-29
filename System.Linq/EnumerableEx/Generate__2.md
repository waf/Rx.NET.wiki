EnumerableEx.Generate&lt;TState, TResult> Method
================================================
Generates a sequence by mimicking a for loop.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static IEnumerable<TResult> Generate<TState, TResult>(
	TState initialState,
	Func<TState, bool> condition,
	Func<TState, TState> iterate,
	Func<TState, TResult> resultSelector
)

```

#### Parameters

##### *initialState*
Type: **TState**  
Initial state of the generator loop.

##### *condition*
Type: [System.Func][2]&lt;**TState**, [Boolean][3]>  
Loop condition.

##### *iterate*
Type: [System.Func][2]&lt;**TState**, **TState**>  
State update function to run after every iteration of the generator loop.

##### *resultSelector*
Type: [System.Func][2]&lt;**TState**, **TResult**>  
Result selector to compute resulting sequence elements.

#### Type Parameters

##### *TState*
State type.

##### *TResult*
Result sequence element type.

#### Return Value
Type: [IEnumerable][4]&lt;**TResult**>  
Sequence obtained by running the generator loop, yielding computed elements.

See Also
--------

#### Reference
[EnumerableEx Class][5]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb549151
[3]: http://msdn.microsoft.com/en-us/library/a28wyd50
[4]: http://msdn.microsoft.com/en-us/library/9eekhta0
[5]: README.md