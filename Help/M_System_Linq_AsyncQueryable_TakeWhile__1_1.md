# AsyncQueryable.TakeWhile(*TSource*) Method (IAsyncQueryable(*TSource*), Expression(Func(*TSource*, Int32, Boolean)))
 

\[Missing <summary> documentation for "M:System.Linq.AsyncQueryable.TakeWhile``1(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Int32,System.Boolean}})"\]

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IAsyncQueryable<TSource> TakeWhile<TSource>(
	this IAsyncQueryable<TSource> source,
	Expression<Func<TSource, int, bool>> predicate
)

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_System_Linq_IAsyncQueryable_1">System.Linq.IAsyncQueryable</a>(*TSource*)<br />\[Missing <param name="source"/> documentation for "M:System.Linq.AsyncQueryable.TakeWhile``1(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Int32,System.Boolean}})"\]</dd><dt>predicate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a>(*TSource*, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>))<br />\[Missing <param name="predicate"/> documentation for "M:System.Linq.AsyncQueryable.TakeWhile``1(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Int32,System.Boolean}})"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>\[Missing <typeparam name="TSource"/> documentation for "M:System.Linq.AsyncQueryable.TakeWhile``1(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Int32,System.Boolean}})"\]</dd></dl>

#### Return Value
Type: <a href="T_System_Linq_IAsyncQueryable_1">IAsyncQueryable</a>(*TSource*)<br />\[Missing <returns> documentation for "M:System.Linq.AsyncQueryable.TakeWhile``1(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Int32,System.Boolean}})"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_System_Linq_IAsyncQueryable_1">IAsyncQueryable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_System_Linq_AsyncQueryable">AsyncQueryable Class</a><br /><a href="Overload_System_Linq_AsyncQueryable_TakeWhile">TakeWhile Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />