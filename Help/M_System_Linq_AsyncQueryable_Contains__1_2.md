# AsyncQueryable.Contains(*TSource*) Method (IAsyncQueryable(*TSource*), *TSource*, IEqualityComparer(*TSource*), CancellationToken)
 

\[Missing <summary> documentation for "M:System.Linq.AsyncQueryable.Contains``1(System.Linq.IAsyncQueryable{``0},``0,System.Collections.Generic.IEqualityComparer{``0},System.Threading.CancellationToken)"\]

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static Task<bool> Contains<TSource>(
	this IAsyncQueryable<TSource> source,
	TSource value,
	IEqualityComparer<TSource> comparer,
	CancellationToken cancellationToken
)

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_System_Linq_IAsyncQueryable_1">System.Linq.IAsyncQueryable</a>(*TSource*)<br />\[Missing <param name="source"/> documentation for "M:System.Linq.AsyncQueryable.Contains``1(System.Linq.IAsyncQueryable{``0},``0,System.Collections.Generic.IEqualityComparer{``0},System.Threading.CancellationToken)"\]</dd><dt>value</dt><dd>Type: *TSource*<br />\[Missing <param name="value"/> documentation for "M:System.Linq.AsyncQueryable.Contains``1(System.Linq.IAsyncQueryable{``0},``0,System.Collections.Generic.IEqualityComparer{``0},System.Threading.CancellationToken)"\]</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(*TSource*)<br />\[Missing <param name="comparer"/> documentation for "M:System.Linq.AsyncQueryable.Contains``1(System.Linq.IAsyncQueryable{``0},``0,System.Collections.Generic.IEqualityComparer{``0},System.Threading.CancellationToken)"\]</dd><dt>cancellationToken</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />\[Missing <param name="cancellationToken"/> documentation for "M:System.Linq.AsyncQueryable.Contains``1(System.Linq.IAsyncQueryable{``0},``0,System.Collections.Generic.IEqualityComparer{``0},System.Threading.CancellationToken)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>\[Missing <typeparam name="TSource"/> documentation for "M:System.Linq.AsyncQueryable.Contains``1(System.Linq.IAsyncQueryable{``0},``0,System.Collections.Generic.IEqualityComparer{``0},System.Threading.CancellationToken)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />\[Missing <returns> documentation for "M:System.Linq.AsyncQueryable.Contains``1(System.Linq.IAsyncQueryable{``0},``0,System.Collections.Generic.IEqualityComparer{``0},System.Threading.CancellationToken)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_System_Linq_IAsyncQueryable_1">IAsyncQueryable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_System_Linq_AsyncQueryable">AsyncQueryable Class</a><br /><a href="Overload_System_Linq_AsyncQueryable_Contains">Contains Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />