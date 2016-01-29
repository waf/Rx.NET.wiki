IOrderedAsyncEnumerable&lt;TElement>.CreateOrderedEnumerable&lt;TKey> Method
============================================================================

[Missing &lt;summary> documentation for "M:System.Linq.IOrderedAsyncEnumerable`1.CreateOrderedEnumerable``1(System.Func{`0,``0},System.Collections.Generic.IComparer{``0},System.Boolean)"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async (in System.Interactive.Async.dll)

Syntax
------

```csharp
IOrderedAsyncEnumerable<TElement> CreateOrderedEnumerable<TKey>(
	Func<TElement, TKey> keySelector,
	IComparer<TKey> comparer,
	bool descending
)

```

#### Parameters

##### *keySelector*
Type: [System.Func][2]&lt;[TElement][3], **TKey**>  

[Missing &lt;param name="keySelector"/> documentation for "M:System.Linq.IOrderedAsyncEnumerable`1.CreateOrderedEnumerable``1(System.Func{`0,``0},System.Collections.Generic.IComparer{``0},System.Boolean)"]


##### *comparer*
Type: [System.Collections.Generic.IComparer][4]&lt;**TKey**>  

[Missing &lt;param name="comparer"/> documentation for "M:System.Linq.IOrderedAsyncEnumerable`1.CreateOrderedEnumerable``1(System.Func{`0,``0},System.Collections.Generic.IComparer{``0},System.Boolean)"]


##### *descending*
Type: [System.Boolean][5]  

[Missing &lt;param name="descending"/> documentation for "M:System.Linq.IOrderedAsyncEnumerable`1.CreateOrderedEnumerable``1(System.Func{`0,``0},System.Collections.Generic.IComparer{``0},System.Boolean)"]


#### Type Parameters

##### *TKey*

[Missing &lt;typeparam name="TKey"/> documentation for "M:System.Linq.IOrderedAsyncEnumerable`1.CreateOrderedEnumerable``1(System.Func{`0,``0},System.Collections.Generic.IComparer{``0},System.Boolean)"]


#### Return Value
Type: [IOrderedAsyncEnumerable][3]&lt;[TElement][3]>  

[Missing &lt;returns> documentation for "M:System.Linq.IOrderedAsyncEnumerable`1.CreateOrderedEnumerable``1(System.Func{`0,``0},System.Collections.Generic.IComparer{``0},System.Boolean)"]


See Also
--------

#### Reference
[IOrderedAsyncEnumerable&lt;TElement> Interface][3]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb549151
[3]: README.md
[4]: http://msdn.microsoft.com/en-us/library/8ehhxeaf
[5]: http://msdn.microsoft.com/en-us/library/a28wyd50