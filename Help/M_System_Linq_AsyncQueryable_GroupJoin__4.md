# AsyncQueryable.GroupJoin(*TOuter*, *TInner*, *TKey*, *TResult*) Method (IAsyncQueryable(*TOuter*), IAsyncEnumerable(*TInner*), Expression(Func(*TOuter*, *TKey*)), Expression(Func(*TInner*, *TKey*)), Expression(Func(*TOuter*, IAsyncEnumerable(*TInner*), *TResult*)))
 

\[Missing <summary> documentation for "M:System.Linq.AsyncQueryable.GroupJoin``4(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3}})"\]

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IAsyncQueryable<TResult> GroupJoin<TOuter, TInner, TKey, TResult>(
	this IAsyncQueryable<TOuter> outer,
	IAsyncEnumerable<TInner> inner,
	Expression<Func<TOuter, TKey>> outerKeySelector,
	Expression<Func<TInner, TKey>> innerKeySelector,
	Expression<Func<TOuter, IAsyncEnumerable<TInner>, TResult>> resultSelector
)

```


#### Parameters
&nbsp;<dl><dt>outer</dt><dd>Type: <a href="T_System_Linq_IAsyncQueryable_1">System.Linq.IAsyncQueryable</a>(*TOuter*)<br />\[Missing <param name="outer"/> documentation for "M:System.Linq.AsyncQueryable.GroupJoin``4(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3}})"\]</dd><dt>inner</dt><dd>Type: <a href="T_System_Collections_Generic_IAsyncEnumerable_1">System.Collections.Generic.IAsyncEnumerable</a>(*TInner*)<br />\[Missing <param name="inner"/> documentation for "M:System.Linq.AsyncQueryable.GroupJoin``4(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3}})"\]</dd><dt>outerKeySelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(*TOuter*, *TKey*))<br />\[Missing <param name="outerKeySelector"/> documentation for "M:System.Linq.AsyncQueryable.GroupJoin``4(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3}})"\]</dd><dt>innerKeySelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(*TInner*, *TKey*))<br />\[Missing <param name="innerKeySelector"/> documentation for "M:System.Linq.AsyncQueryable.GroupJoin``4(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3}})"\]</dd><dt>resultSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a>(*TOuter*, <a href="T_System_Collections_Generic_IAsyncEnumerable_1">IAsyncEnumerable</a>(*TInner*), *TResult*))<br />\[Missing <param name="resultSelector"/> documentation for "M:System.Linq.AsyncQueryable.GroupJoin``4(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3}})"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TOuter</dt><dd>\[Missing <typeparam name="TOuter"/> documentation for "M:System.Linq.AsyncQueryable.GroupJoin``4(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3}})"\]</dd><dt>TInner</dt><dd>\[Missing <typeparam name="TInner"/> documentation for "M:System.Linq.AsyncQueryable.GroupJoin``4(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3}})"\]</dd><dt>TKey</dt><dd>\[Missing <typeparam name="TKey"/> documentation for "M:System.Linq.AsyncQueryable.GroupJoin``4(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3}})"\]</dd><dt>TResult</dt><dd>\[Missing <typeparam name="TResult"/> documentation for "M:System.Linq.AsyncQueryable.GroupJoin``4(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3}})"\]</dd></dl>

#### Return Value
Type: <a href="T_System_Linq_IAsyncQueryable_1">IAsyncQueryable</a>(*TResult*)<br />\[Missing <returns> documentation for "M:System.Linq.AsyncQueryable.GroupJoin``4(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``2}},System.Linq.Expressions.Expression{System.Func{``1,``2}},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IAsyncEnumerable{``1},``3}})"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_System_Linq_IAsyncQueryable_1">IAsyncQueryable</a>(*TOuter*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_System_Linq_AsyncQueryable">AsyncQueryable Class</a><br /><a href="Overload_System_Linq_AsyncQueryable_GroupJoin">GroupJoin Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />