# EnumerableEx.Create(*T*) Method (Action(IYielder(*T*)))
 

Creates an enumerable sequence based on an asynchronous method that provides a yielder.

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive (in System.Interactive.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IEnumerable<T> Create<T>(
	Action<IYielder<T>> create
)

```


#### Parameters
&nbsp;<dl><dt>create</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="T_System_Linq_IYielder_1">IYielder</a>(*T*))<br />Delegate implementing an asynchronous method that can use the specified yielder to yield return values.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Result sequence element type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*)<br />Sequence that will use the asynchronous method to obtain its elements.

## See Also


#### Reference
<a href="T_System_Linq_EnumerableEx">EnumerableEx Class</a><br /><a href="Overload_System_Linq_EnumerableEx_Create">Create Overload</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />