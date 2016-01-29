# AsyncEnumerable.Catch(*TSource*, *TException*) Method (IAsyncEnumerable(*TSource*), Func(*TException*, IAsyncEnumerable(*TSource*)))
 

\[Missing <summary> documentation for "M:System.Linq.AsyncEnumerable.Catch``2(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``0}})"\]

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive.Async (in System.Interactive.Async.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IAsyncEnumerable<TSource> Catch<TSource, TException>(
	this IAsyncEnumerable<TSource> source,
	Func<TException, IAsyncEnumerable<TSource>> handler
)
where TException : Exception

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_System_Collections_Generic_IAsyncEnumerable_1">System.Collections.Generic.IAsyncEnumerable</a>(*TSource*)<br />\[Missing <param name="source"/> documentation for "M:System.Linq.AsyncEnumerable.Catch``2(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``0}})"\]</dd><dt>handler</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TException*, <a href="T_System_Collections_Generic_IAsyncEnumerable_1">IAsyncEnumerable</a>(*TSource*))<br />\[Missing <param name="handler"/> documentation for "M:System.Linq.AsyncEnumerable.Catch``2(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``0}})"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>\[Missing <typeparam name="TSource"/> documentation for "M:System.Linq.AsyncEnumerable.Catch``2(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``0}})"\]</dd><dt>TException</dt><dd>\[Missing <typeparam name="TException"/> documentation for "M:System.Linq.AsyncEnumerable.Catch``2(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``0}})"\]</dd></dl>

#### Return Value
Type: <a href="T_System_Collections_Generic_IAsyncEnumerable_1">IAsyncEnumerable</a>(*TSource*)<br />\[Missing <returns> documentation for "M:System.Linq.AsyncEnumerable.Catch``2(System.Collections.Generic.IAsyncEnumerable{``0},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``0}})"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_System_Collections_Generic_IAsyncEnumerable_1">IAsyncEnumerable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_System_Linq_AsyncEnumerable">AsyncEnumerable Class</a><br /><a href="Overload_System_Linq_AsyncEnumerable_Catch">Catch Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />