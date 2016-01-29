# EnumerableEx.Using(*TSource*, *TResource*) Method 
 

Generates a sequence that's dependent on a resource object whose lifetime is determined by the sequence usage duration.

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive (in System.Interactive.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IEnumerable<TSource> Using<TSource, TResource>(
	Func<TResource> resourceFactory,
	Func<TResource, IEnumerable<TSource>> enumerableFactory
)
where TResource : IDisposable

```


#### Parameters
&nbsp;<dl><dt>resourceFactory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">System.Func</a>(*TResource*)<br />Resource factory function.</dd><dt>enumerableFactory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TResource*, <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TSource*))<br />Enumerable factory function, having access to the obtained resource.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>Source element type.</dd><dt>TResource</dt><dd>Resource type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TSource*)<br />Sequence whose use controls the lifetime of the associated obtained resource.

## See Also


#### Reference
<a href="T_System_Linq_EnumerableEx">EnumerableEx Class</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />