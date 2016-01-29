# AsyncQueryable.SelectMany(*TSource*, *TCollection*, *TResult*) Method (IAsyncQueryable(*TSource*), Expression(Func(*TSource*, Int32, IAsyncEnumerable(*TCollection*))), Expression(Func(*TSource*, *TCollection*, *TResult*)))
 

\[Missing <summary> documentation for "M:System.Linq.AsyncQueryable.SelectMany``3(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}}},System.Linq.Expressions.Expression{System.Func{``0,``1,``2}})"\]

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IAsyncQueryable<TResult> SelectMany<TSource, TCollection, TResult>(
	this IAsyncQueryable<TSource> source,
	Expression<Func<TSource, int, IAsyncEnumerable<TCollection>>> selector,
	Expression<Func<TSource, TCollection, TResult>> resultSelector
)

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_System_Linq_IAsyncQueryable_1">System.Linq.IAsyncQueryable</a>(*TSource*)<br />\[Missing <param name="source"/> documentation for "M:System.Linq.AsyncQueryable.SelectMany``3(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}}},System.Linq.Expressions.Expression{System.Func{``0,``1,``2}})"\]</dd><dt>selector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a>(*TSource*, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>, <a href="T_System_Collections_Generic_IAsyncEnumerable_1">IAsyncEnumerable</a>(*TCollection*)))<br />\[Missing <param name="selector"/> documentation for "M:System.Linq.AsyncQueryable.SelectMany``3(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}}},System.Linq.Expressions.Expression{System.Func{``0,``1,``2}})"\]</dd><dt>resultSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a>(*TSource*, *TCollection*, *TResult*))<br />\[Missing <param name="resultSelector"/> documentation for "M:System.Linq.AsyncQueryable.SelectMany``3(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}}},System.Linq.Expressions.Expression{System.Func{``0,``1,``2}})"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>\[Missing <typeparam name="TSource"/> documentation for "M:System.Linq.AsyncQueryable.SelectMany``3(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}}},System.Linq.Expressions.Expression{System.Func{``0,``1,``2}})"\]</dd><dt>TCollection</dt><dd>\[Missing <typeparam name="TCollection"/> documentation for "M:System.Linq.AsyncQueryable.SelectMany``3(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}}},System.Linq.Expressions.Expression{System.Func{``0,``1,``2}})"\]</dd><dt>TResult</dt><dd>\[Missing <typeparam name="TResult"/> documentation for "M:System.Linq.AsyncQueryable.SelectMany``3(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}}},System.Linq.Expressions.Expression{System.Func{``0,``1,``2}})"\]</dd></dl>

#### Return Value
Type: <a href="T_System_Linq_IAsyncQueryable_1">IAsyncQueryable</a>(*TResult*)<br />\[Missing <returns> documentation for "M:System.Linq.AsyncQueryable.SelectMany``3(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}}},System.Linq.Expressions.Expression{System.Func{``0,``1,``2}})"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_System_Linq_IAsyncQueryable_1">IAsyncQueryable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_System_Linq_AsyncQueryable">AsyncQueryable Class</a><br /><a href="Overload_System_Linq_AsyncQueryable_SelectMany">SelectMany Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />