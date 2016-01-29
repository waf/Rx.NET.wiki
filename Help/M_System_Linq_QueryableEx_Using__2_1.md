# QueryableEx.Using(*TSource*, *TResource*) Method (IQueryProvider, Expression(Func(*TResource*)), Expression(Func(*TResource*, IEnumerable(*TSource*))))
 

Generates a sequence that's dependent on a resource object whose lifetime is determined by the sequence usage duration.

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive.Providers (in System.Interactive.Providers.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IQueryable<TSource> Using<TSource, TResource>(
	this IQueryProvider provider,
	Expression<Func<TResource>> resourceFactory,
	Expression<Func<TResource, IEnumerable<TSource>>> enumerableFactory
)
where TResource : IDisposable

```


#### Parameters
&nbsp;<dl><dt>provider</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb535034" target="_blank">System.Linq.IQueryProvider</a><br />Query provider.</dd><dt>resourceFactory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a>(*TResource*))<br />Resource factory function.</dd><dt>enumerableFactory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(*TResource*, <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TSource*)))<br />Enumerable factory function, having access to the obtained resource.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>Source element type.</dd><dt>TResource</dt><dd>Resource type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb351562" target="_blank">IQueryable</a>(*TSource*)<br />Sequence whose use controls the lifetime of the associated obtained resource.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bb535034" target="_blank">IQueryProvider</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_System_Linq_QueryableEx">QueryableEx Class</a><br /><a href="Overload_System_Linq_QueryableEx_Using">Using Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />