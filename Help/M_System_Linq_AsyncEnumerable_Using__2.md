# AsyncEnumerable.Using(*TSource*, *TResource*) Method 
 

\[Missing <summary> documentation for "M:System.Linq.AsyncEnumerable.Using``2(System.Func{``1},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``0}})"\]

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive.Async (in System.Interactive.Async.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IAsyncEnumerable<TSource> Using<TSource, TResource>(
	Func<TResource> resourceFactory,
	Func<TResource, IAsyncEnumerable<TSource>> enumerableFactory
)
where TResource : IDisposable

```


#### Parameters
&nbsp;<dl><dt>resourceFactory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">System.Func</a>(*TResource*)<br />\[Missing <param name="resourceFactory"/> documentation for "M:System.Linq.AsyncEnumerable.Using``2(System.Func{``1},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``0}})"\]</dd><dt>enumerableFactory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TResource*, <a href="T_System_Collections_Generic_IAsyncEnumerable_1">IAsyncEnumerable</a>(*TSource*))<br />\[Missing <param name="enumerableFactory"/> documentation for "M:System.Linq.AsyncEnumerable.Using``2(System.Func{``1},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``0}})"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>\[Missing <typeparam name="TSource"/> documentation for "M:System.Linq.AsyncEnumerable.Using``2(System.Func{``1},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``0}})"\]</dd><dt>TResource</dt><dd>\[Missing <typeparam name="TResource"/> documentation for "M:System.Linq.AsyncEnumerable.Using``2(System.Func{``1},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``0}})"\]</dd></dl>

#### Return Value
Type: <a href="T_System_Collections_Generic_IAsyncEnumerable_1">IAsyncEnumerable</a>(*TSource*)<br />\[Missing <returns> documentation for "M:System.Linq.AsyncEnumerable.Using``2(System.Func{``1},System.Func{``1,System.Collections.Generic.IAsyncEnumerable{``0}})"\]

## See Also


#### Reference
<a href="T_System_Linq_AsyncEnumerable">AsyncEnumerable Class</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />