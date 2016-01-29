# EnumerableEx.Do(*TSource*) Method (IEnumerable(*TSource*), Action(*TSource*), Action(Exception), Action)
 

Lazily invokes an action for each value in the sequence, and executes an action upon successful or exceptional termination.

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive (in System.Interactive.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IEnumerable<TSource> Do<TSource>(
	this IEnumerable<TSource> source,
	Action<TSource> onNext,
	Action<Exception> onError,
	Action onCompleted
)

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*TSource*)<br />Source sequence.</dd><dt>onNext</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(*TSource*)<br />Action to invoke for each element.</dd><dt>onError</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>)<br />Action to invoke on exceptional termination of the sequence.</dd><dt>onCompleted</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">System.Action</a><br />Action to invoke on successful termination of the sequence.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>Source sequence element type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TSource*)<br />Sequence exhibiting the specified side-effects upon enumeration.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_System_Linq_EnumerableEx">EnumerableEx Class</a><br /><a href="Overload_System_Linq_EnumerableEx_Do">Do Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />