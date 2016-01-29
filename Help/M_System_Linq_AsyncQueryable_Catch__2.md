# AsyncQueryable.Catch(*TSource*, *TException*) Method (IAsyncQueryable(*TSource*), Expression(Func(*TException*, IAsyncEnumerable(*TSource*))))
 

\[Missing <summary> documentation for "M:System.Linq.AsyncQueryable.Catch``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``0}}})"\]

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IAsyncQueryable<TSource> Catch<TSource, TException>(
	this IAsyncQueryable<TSource> source,
	Expression<Func<TException, IAsyncEnumerable<TSource>>> handler
)

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_System_Linq_IAsyncQueryable_1">System.Linq.IAsyncQueryable</a>(*TSource*)<br />\[Missing <param name="source"/> documentation for "M:System.Linq.AsyncQueryable.Catch``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``0}}})"\]</dd><dt>handler</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(*TException*, <a href="T_System_Collections_Generic_IAsyncEnumerable_1">IAsyncEnumerable</a>(*TSource*)))<br />\[Missing <param name="handler"/> documentation for "M:System.Linq.AsyncQueryable.Catch``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``0}}})"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>\[Missing <typeparam name="TSource"/> documentation for "M:System.Linq.AsyncQueryable.Catch``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``0}}})"\]</dd><dt>TException</dt><dd>\[Missing <typeparam name="TException"/> documentation for "M:System.Linq.AsyncQueryable.Catch``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``0}}})"\]</dd></dl>

#### Return Value
Type: <a href="T_System_Linq_IAsyncQueryable_1">IAsyncQueryable</a>(*TSource*)<br />\[Missing <returns> documentation for "M:System.Linq.AsyncQueryable.Catch``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``0}}})"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_System_Linq_IAsyncQueryable_1">IAsyncQueryable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_System_Linq_AsyncQueryable">AsyncQueryable Class</a><br /><a href="Overload_System_Linq_AsyncQueryable_Catch">Catch Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />