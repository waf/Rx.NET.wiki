# EnumerableEx.Share(*TSource*) Method (IEnumerable(*TSource*))
 

Creates a buffer with a shared view over the source sequence, causing each enumerator to fetch the next element from the source sequence.

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive (in System.Interactive.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IBuffer<TSource> Share<TSource>(
	this IEnumerable<TSource> source
)

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*TSource*)<br />Source sequence.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>Source sequence element type.</dd></dl>

#### Return Value
Type: <a href="T_System_Linq_IBuffer_1">IBuffer</a>(*TSource*)<br />Buffer enabling each enumerator to retrieve elements from the shared source sequence.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Examples
var rng = Enumerable.Range(0, 10).Share(); var e1 = rng.GetEnumerator(); // Both e1 and e2 will consume elements from var e2 = rng.GetEnumerator(); // the source sequence. Assert.IsTrue(e1.MoveNext()); Assert.AreEqual(0, e1.Current); Assert.IsTrue(e1.MoveNext()); Assert.AreEqual(1, e1.Current); Assert.IsTrue(e2.MoveNext()); // e2 "steals" element 2 Assert.AreEqual(2, e2.Current); Assert.IsTrue(e1.MoveNext()); // e1 can't see element 2 Assert.AreEqual(3, e1.Current);

## See Also


#### Reference
<a href="T_System_Linq_EnumerableEx">EnumerableEx Class</a><br /><a href="Overload_System_Linq_EnumerableEx_Share">Share Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />