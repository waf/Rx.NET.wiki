# IOrderedAsyncEnumerable(*TElement*).CreateOrderedEnumerable(*TKey*) Method 
 

\[Missing <summary> documentation for "M:System.Linq.IOrderedAsyncEnumerable`1.CreateOrderedEnumerable``1(System.Func{`0,``0},System.Collections.Generic.IComparer{``0},System.Boolean)"\]

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive.Async (in System.Interactive.Async.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
IOrderedAsyncEnumerable<TElement> CreateOrderedEnumerable<TKey>(
	Func<TElement, TKey> keySelector,
	IComparer<TKey> comparer,
	bool descending
)

```


#### Parameters
&nbsp;<dl><dt>keySelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_System_Linq_IOrderedAsyncEnumerable_1">*TElement*</a>, *TKey*)<br />\[Missing <param name="keySelector"/> documentation for "M:System.Linq.IOrderedAsyncEnumerable`1.CreateOrderedEnumerable``1(System.Func{`0,``0},System.Collections.Generic.IComparer{``0},System.Boolean)"\]</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">System.Collections.Generic.IComparer</a>(*TKey*)<br />\[Missing <param name="comparer"/> documentation for "M:System.Linq.IOrderedAsyncEnumerable`1.CreateOrderedEnumerable``1(System.Func{`0,``0},System.Collections.Generic.IComparer{``0},System.Boolean)"\]</dd><dt>descending</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />\[Missing <param name="descending"/> documentation for "M:System.Linq.IOrderedAsyncEnumerable`1.CreateOrderedEnumerable``1(System.Func{`0,``0},System.Collections.Generic.IComparer{``0},System.Boolean)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TKey</dt><dd>\[Missing <typeparam name="TKey"/> documentation for "M:System.Linq.IOrderedAsyncEnumerable`1.CreateOrderedEnumerable``1(System.Func{`0,``0},System.Collections.Generic.IComparer{``0},System.Boolean)"\]</dd></dl>

#### Return Value
Type: <a href="T_System_Linq_IOrderedAsyncEnumerable_1">IOrderedAsyncEnumerable</a>(<a href="T_System_Linq_IOrderedAsyncEnumerable_1">*TElement*</a>)<br />\[Missing <returns> documentation for "M:System.Linq.IOrderedAsyncEnumerable`1.CreateOrderedEnumerable``1(System.Func{`0,``0},System.Collections.Generic.IComparer{``0},System.Boolean)"\]

## See Also


#### Reference
<a href="T_System_Linq_IOrderedAsyncEnumerable_1">IOrderedAsyncEnumerable(TElement) Interface</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />