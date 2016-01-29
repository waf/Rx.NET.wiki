# EnumerableEx.Memoize(*TSource*, *TResult*) Method (IEnumerable(*TSource*), Int32, Func(IEnumerable(*TSource*), IEnumerable(*TResult*)))
 

Memoizes the source sequence within a selector function where a specified number of enumerators can get access to all of the sequence's elements without causing multiple enumerations over the source.

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive (in System.Interactive.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IEnumerable<TResult> Memoize<TSource, TResult>(
	this IEnumerable<TSource> source,
	int readerCount,
	Func<IEnumerable<TSource>, IEnumerable<TResult>> selector
)

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*TSource*)<br />Source sequence.</dd><dt>readerCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of enumerators that can access the underlying buffer. Once every enumerator has obtained an element from the buffer, the element is removed from the buffer.</dd><dt>selector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TSource*), <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TResult*))<br />Selector function with memoized access to the source sequence for a specified number of enumerators.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>Source sequence element type.</dd><dt>TResult</dt><dd>Result sequence element type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TResult*)<br />Sequence resulting from applying the selector function to the memoized view over the source sequence.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_System_Linq_EnumerableEx">EnumerableEx Class</a><br /><a href="Overload_System_Linq_EnumerableEx_Memoize">Memoize Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />