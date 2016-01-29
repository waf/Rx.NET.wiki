AsyncEnumerable.Generate&lt;TState, TResult> Method
===================================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncEnumerable.Generate``2(``0,System.Func{``0,System.Boolean},System.Func{``0,``0},System.Func{``0,``1})"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async (in System.Interactive.Async.dll)

Syntax
------

```csharp
public static IAsyncEnumerable<TResult> Generate<TState, TResult>(
	TState initialState,
	Func<TState, bool> condition,
	Func<TState, TState> iterate,
	Func<TState, TResult> resultSelector
)

```

#### Parameters

##### *initialState*
Type: **TState**  

[Missing &lt;param name="initialState"/> documentation for "M:System.Linq.AsyncEnumerable.Generate``2(``0,System.Func{``0,System.Boolean},System.Func{``0,``0},System.Func{``0,``1})"]


##### *condition*
Type: [System.Func][2]&lt;**TState**, [Boolean][3]>  

[Missing &lt;param name="condition"/> documentation for "M:System.Linq.AsyncEnumerable.Generate``2(``0,System.Func{``0,System.Boolean},System.Func{``0,``0},System.Func{``0,``1})"]


##### *iterate*
Type: [System.Func][2]&lt;**TState**, **TState**>  

[Missing &lt;param name="iterate"/> documentation for "M:System.Linq.AsyncEnumerable.Generate``2(``0,System.Func{``0,System.Boolean},System.Func{``0,``0},System.Func{``0,``1})"]


##### *resultSelector*
Type: [System.Func][2]&lt;**TState**, **TResult**>  

[Missing &lt;param name="resultSelector"/> documentation for "M:System.Linq.AsyncEnumerable.Generate``2(``0,System.Func{``0,System.Boolean},System.Func{``0,``0},System.Func{``0,``1})"]


#### Type Parameters

##### *TState*

[Missing &lt;typeparam name="TState"/> documentation for "M:System.Linq.AsyncEnumerable.Generate``2(``0,System.Func{``0,System.Boolean},System.Func{``0,``0},System.Func{``0,``1})"]


##### *TResult*

[Missing &lt;typeparam name="TResult"/> documentation for "M:System.Linq.AsyncEnumerable.Generate``2(``0,System.Func{``0,System.Boolean},System.Func{``0,``0},System.Func{``0,``1})"]


#### Return Value
Type: [IAsyncEnumerable][4]&lt;**TResult**>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncEnumerable.Generate``2(``0,System.Func{``0,System.Boolean},System.Func{``0,``0},System.Func{``0,``1})"]


See Also
--------

#### Reference
[AsyncEnumerable Class][5]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb549151
[3]: http://msdn.microsoft.com/en-us/library/a28wyd50
[4]: ../../System.Collections.Generic/IAsyncEnumerable_1/README.md
[5]: README.md