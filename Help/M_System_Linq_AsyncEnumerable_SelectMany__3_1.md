# AsyncEnumerable.SelectMany(*TSource*, *TCollection*, *TResult*) Method (IAsyncEnumerable(*TSource*), Func(*TSource*, Int32, IAsyncEnumerable(*TCollection*)), Func(*TSource*, *TCollection*, *TResult*))
 

\[Missing <summary> documentation for "M:System.Linq.AsyncEnumerable.SelectMany``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}},System.Func{``0,``1,``2})"\]

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive.Async (in System.Interactive.Async.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IAsyncEnumerable<TResult> SelectMany<TSource, TCollection, TResult>(
	this IAsyncEnumerable<TSource> source,
	Func<TSource, int, IAsyncEnumerable<TCollection>> selector,
	Func<TSource, TCollection, TResult> resultSelector
)

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_System_Collections_Generic_IAsyncEnumerable_1">System.Collections.Generic.IAsyncEnumerable</a>(*TSource*)<br />\[Missing <param name="source"/> documentation for "M:System.Linq.AsyncEnumerable.SelectMany``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}},System.Func{``0,``1,``2})"\]</dd><dt>selector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">System.Func</a>(*TSource*, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>, <a href="T_System_Collections_Generic_IAsyncEnumerable_1">IAsyncEnumerable</a>(*TCollection*))<br />\[Missing <param name="selector"/> documentation for "M:System.Linq.AsyncEnumerable.SelectMany``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}},System.Func{``0,``1,``2})"\]</dd><dt>resultSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">System.Func</a>(*TSource*, *TCollection*, *TResult*)<br />\[Missing <param name="resultSelector"/> documentation for "M:System.Linq.AsyncEnumerable.SelectMany``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}},System.Func{``0,``1,``2})"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>\[Missing <typeparam name="TSource"/> documentation for "M:System.Linq.AsyncEnumerable.SelectMany``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}},System.Func{``0,``1,``2})"\]</dd><dt>TCollection</dt><dd>\[Missing <typeparam name="TCollection"/> documentation for "M:System.Linq.AsyncEnumerable.SelectMany``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}},System.Func{``0,``1,``2})"\]</dd><dt>TResult</dt><dd>\[Missing <typeparam name="TResult"/> documentation for "M:System.Linq.AsyncEnumerable.SelectMany``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}},System.Func{``0,``1,``2})"\]</dd></dl>

#### Return Value
Type: <a href="T_System_Collections_Generic_IAsyncEnumerable_1">IAsyncEnumerable</a>(*TResult*)<br />\[Missing <returns> documentation for "M:System.Linq.AsyncEnumerable.SelectMany``3(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}},System.Func{``0,``1,``2})"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_System_Collections_Generic_IAsyncEnumerable_1">IAsyncEnumerable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_System_Linq_AsyncEnumerable">AsyncEnumerable Class</a><br /><a href="Overload_System_Linq_AsyncEnumerable_SelectMany">SelectMany Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />