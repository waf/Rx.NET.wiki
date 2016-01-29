AsyncQueryable.Max&lt;TSource> Method (IAsyncQueryable&lt;TSource>, IComparer&lt;TSource>, CancellationToken)
=============================================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncQueryable.Max``1(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IComparer{``0},System.Threading.CancellationToken)"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll)

Syntax
------

```csharp
public static Task<TSource> Max<TSource>(
	this IAsyncQueryable<TSource> source,
	IComparer<TSource> comparer,
	CancellationToken cancellationToken
)

```

#### Parameters

##### *source*
Type: [System.Linq.IAsyncQueryable][2]&lt;**TSource**>  

[Missing &lt;param name="source"/> documentation for "M:System.Linq.AsyncQueryable.Max``1(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IComparer{``0},System.Threading.CancellationToken)"]


##### *comparer*
Type: [System.Collections.Generic.IComparer][3]&lt;**TSource**>  

[Missing &lt;param name="comparer"/> documentation for "M:System.Linq.AsyncQueryable.Max``1(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IComparer{``0},System.Threading.CancellationToken)"]


##### *cancellationToken*
Type: [System.Threading.CancellationToken][4]  

[Missing &lt;param name="cancellationToken"/> documentation for "M:System.Linq.AsyncQueryable.Max``1(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IComparer{``0},System.Threading.CancellationToken)"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.AsyncQueryable.Max``1(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IComparer{``0},System.Threading.CancellationToken)"]


#### Return Value
Type: [Task][5]&lt;**TSource**>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncQueryable.Max``1(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IComparer{``0},System.Threading.CancellationToken)"]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IAsyncQueryable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][6] or [Extension Methods (C# Programming Guide)][7].

See Also
--------

#### Reference
[AsyncQueryable Class][8]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: ../IAsyncQueryable_1/README.md
[3]: http://msdn.microsoft.com/en-us/library/8ehhxeaf
[4]: http://msdn.microsoft.com/en-us/library/dd384802
[5]: http://msdn.microsoft.com/en-us/library/dd321424
[6]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[7]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[8]: README.md