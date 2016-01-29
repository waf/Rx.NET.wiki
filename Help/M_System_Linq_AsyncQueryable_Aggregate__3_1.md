# AsyncQueryable.Aggregate(*TSource*, *TAccumulate*, *TResult*) Method (IAsyncQueryable(*TSource*), *TAccumulate*, Expression(Func(*TAccumulate*, *TSource*, *TAccumulate*)), Expression(Func(*TAccumulate*, *TResult*)), CancellationToken)
 

\[Missing <summary> documentation for "M:System.Linq.AsyncQueryable.Aggregate``3(System.Linq.IAsyncQueryable{``0},``1,System.Linq.Expressions.Expression{System.Func{``1,``0,``1}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Threading.CancellationToken)"\]

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static Task<TResult> Aggregate<TSource, TAccumulate, TResult>(
	this IAsyncQueryable<TSource> source,
	TAccumulate seed,
	Expression<Func<TAccumulate, TSource, TAccumulate>> accumulator,
	Expression<Func<TAccumulate, TResult>> resultSelector,
	CancellationToken cancellationToken
)

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_System_Linq_IAsyncQueryable_1">System.Linq.IAsyncQueryable</a>(*TSource*)<br />\[Missing <param name="source"/> documentation for "M:System.Linq.AsyncQueryable.Aggregate``3(System.Linq.IAsyncQueryable{``0},``1,System.Linq.Expressions.Expression{System.Func{``1,``0,``1}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Threading.CancellationToken)"\]</dd><dt>seed</dt><dd>Type: *TAccumulate*<br />\[Missing <param name="seed"/> documentation for "M:System.Linq.AsyncQueryable.Aggregate``3(System.Linq.IAsyncQueryable{``0},``1,System.Linq.Expressions.Expression{System.Func{``1,``0,``1}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Threading.CancellationToken)"\]</dd><dt>accumulator</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a>(*TAccumulate*, *TSource*, *TAccumulate*))<br />\[Missing <param name="accumulator"/> documentation for "M:System.Linq.AsyncQueryable.Aggregate``3(System.Linq.IAsyncQueryable{``0},``1,System.Linq.Expressions.Expression{System.Func{``1,``0,``1}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Threading.CancellationToken)"\]</dd><dt>resultSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(*TAccumulate*, *TResult*))<br />\[Missing <param name="resultSelector"/> documentation for "M:System.Linq.AsyncQueryable.Aggregate``3(System.Linq.IAsyncQueryable{``0},``1,System.Linq.Expressions.Expression{System.Func{``1,``0,``1}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Threading.CancellationToken)"\]</dd><dt>cancellationToken</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />\[Missing <param name="cancellationToken"/> documentation for "M:System.Linq.AsyncQueryable.Aggregate``3(System.Linq.IAsyncQueryable{``0},``1,System.Linq.Expressions.Expression{System.Func{``1,``0,``1}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Threading.CancellationToken)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>\[Missing <typeparam name="TSource"/> documentation for "M:System.Linq.AsyncQueryable.Aggregate``3(System.Linq.IAsyncQueryable{``0},``1,System.Linq.Expressions.Expression{System.Func{``1,``0,``1}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Threading.CancellationToken)"\]</dd><dt>TAccumulate</dt><dd>\[Missing <typeparam name="TAccumulate"/> documentation for "M:System.Linq.AsyncQueryable.Aggregate``3(System.Linq.IAsyncQueryable{``0},``1,System.Linq.Expressions.Expression{System.Func{``1,``0,``1}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Threading.CancellationToken)"\]</dd><dt>TResult</dt><dd>\[Missing <typeparam name="TResult"/> documentation for "M:System.Linq.AsyncQueryable.Aggregate``3(System.Linq.IAsyncQueryable{``0},``1,System.Linq.Expressions.Expression{System.Func{``1,``0,``1}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Threading.CancellationToken)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(*TResult*)<br />\[Missing <returns> documentation for "M:System.Linq.AsyncQueryable.Aggregate``3(System.Linq.IAsyncQueryable{``0},``1,System.Linq.Expressions.Expression{System.Func{``1,``0,``1}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Threading.CancellationToken)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_System_Linq_IAsyncQueryable_1">IAsyncQueryable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_System_Linq_AsyncQueryable">AsyncQueryable Class</a><br /><a href="Overload_System_Linq_AsyncQueryable_Aggregate">Aggregate Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />