# AsyncEnumerable.Do(*TSource*) Method (IAsyncEnumerable(*TSource*), Action(*TSource*), Action(Exception), Action)
 

\[Missing <summary> documentation for "M:System.Linq.AsyncEnumerable.Do``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Action{``0},System.Action{System.Exception},System.Action)"\]

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive.Async (in System.Interactive.Async.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IAsyncEnumerable<TSource> Do<TSource>(
	this IAsyncEnumerable<TSource> source,
	Action<TSource> onNext,
	Action<Exception> onError,
	Action onCompleted
)

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_System_Collections_Generic_IAsyncEnumerable_1">System.Collections.Generic.IAsyncEnumerable</a>(*TSource*)<br />\[Missing <param name="source"/> documentation for "M:System.Linq.AsyncEnumerable.Do``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Action{``0},System.Action{System.Exception},System.Action)"\]</dd><dt>onNext</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(*TSource*)<br />\[Missing <param name="onNext"/> documentation for "M:System.Linq.AsyncEnumerable.Do``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Action{``0},System.Action{System.Exception},System.Action)"\]</dd><dt>onError</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>)<br />\[Missing <param name="onError"/> documentation for "M:System.Linq.AsyncEnumerable.Do``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Action{``0},System.Action{System.Exception},System.Action)"\]</dd><dt>onCompleted</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">System.Action</a><br />\[Missing <param name="onCompleted"/> documentation for "M:System.Linq.AsyncEnumerable.Do``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Action{``0},System.Action{System.Exception},System.Action)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>\[Missing <typeparam name="TSource"/> documentation for "M:System.Linq.AsyncEnumerable.Do``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Action{``0},System.Action{System.Exception},System.Action)"\]</dd></dl>

#### Return Value
Type: <a href="T_System_Collections_Generic_IAsyncEnumerable_1">IAsyncEnumerable</a>(*TSource*)<br />\[Missing <returns> documentation for "M:System.Linq.AsyncEnumerable.Do``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Action{``0},System.Action{System.Exception},System.Action)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_System_Collections_Generic_IAsyncEnumerable_1">IAsyncEnumerable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_System_Linq_AsyncEnumerable">AsyncEnumerable Class</a><br /><a href="Overload_System_Linq_AsyncEnumerable_Do">Do Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />