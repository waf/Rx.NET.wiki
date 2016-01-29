# AsyncQueryable.AsAsyncQueryable(*TElement*) Method 
 

Converts the specified asynchronous enumerable sequence to an expression representation.

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public static IAsyncQueryable<TElement> AsAsyncQueryable<TElement>(
	this IAsyncEnumerable<TElement> source
)

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_System_Collections_Generic_IAsyncEnumerable_1">System.Collections.Generic.IAsyncEnumerable</a>(*TElement*)<br />The asynchronous enumerable sequence to represent using an expression tree.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TElement</dt><dd>The type of the elements in the sequence.</dd></dl>

#### Return Value
Type: <a href="T_System_Linq_IAsyncQueryable_1">IAsyncQueryable</a>(*TElement*)<br />An asynchronous enumerable sequence using an expression tree to represent the specified asynchronous enumerable sequence.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_System_Collections_Generic_IAsyncEnumerable_1">IAsyncEnumerable</a>(*TElement*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_System_Linq_AsyncQueryable">AsyncQueryable Class</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />