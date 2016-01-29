# EnumerableEx.Memoize(*TSource*) Method (IEnumerable(*TSource*))
 

Creates a buffer with a view over the source sequence, causing each enumerator to obtain access to all of the sequence's elements without causing multiple enumerations over the source.

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive (in System.Interactive.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IBuffer<TSource> Memoize<TSource>(
	this IEnumerable<TSource> source
)

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*TSource*)<br />Source sequence.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>Source sequence element type.</dd></dl>

#### Return Value
Type: <a href="T_System_Linq_IBuffer_1">IBuffer</a>(*TSource*)<br />Buffer enabling each enumerator to retrieve all elements from the shared source sequence, without duplicating source enumeration side-effects.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Examples
var rng = Enumerable.Range(0, 10).Do(x => Console.WriteLine(x)).Memoize(); var e1 = rng.GetEnumerator(); Assert.IsTrue(e1.MoveNext()); // Prints 0 Assert.AreEqual(0, e1.Current); Assert.IsTrue(e1.MoveNext()); // Prints 1 Assert.AreEqual(1, e1.Current); var e2 = rng.GetEnumerator(); Assert.IsTrue(e2.MoveNext()); // Doesn't print anything; the side-effect of Do Assert.AreEqual(0, e2.Current); // has already taken place during e1's iteration. Assert.IsTrue(e1.MoveNext()); // Prints 2 Assert.AreEqual(2, e1.Current);

## See Also


#### Reference
<a href="T_System_Linq_EnumerableEx">EnumerableEx Class</a><br /><a href="Overload_System_Linq_EnumerableEx_Memoize">Memoize Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />