# IAsyncQueryProvider.CreateQuery(*TElement*) Method 
 

Creates a new asynchronous enumerable sequence represented by an expression tree.

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
IAsyncQueryable<TElement> CreateQuery<TElement>(
	Expression expression
)

```


#### Parameters
&nbsp;<dl><dt>expression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb356138" target="_blank">System.Linq.Expressions.Expression</a><br />The expression tree representing the asynchronous enumerable sequence.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TElement</dt><dd>The type of the elements in the sequence.</dd></dl>

#### Return Value
Type: <a href="T_System_Linq_IAsyncQueryable_1">IAsyncQueryable</a>(*TElement*)<br />Asynchronous enumerable sequence represented by the specified expression tree.

## See Also


#### Reference
<a href="T_System_Linq_IAsyncQueryProvider">IAsyncQueryProvider Interface</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />