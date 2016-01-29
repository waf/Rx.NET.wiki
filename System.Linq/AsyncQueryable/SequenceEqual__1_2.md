AsyncQueryable.SequenceEqual&lt;TSource> Method (IAsyncQueryable&lt;TSource>, IAsyncEnumerable&lt;TSource>, IEqualityComparer&lt;TSource>, CancellationToken)
=============================================================================================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncQueryable.SequenceEqual``1(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``0},System.Collections.Generic.IEqualityComparer{``0},System.Threading.CancellationToken)"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll)

Syntax
------

```csharp
public static Task<bool> SequenceEqual<TSource>(
	this IAsyncQueryable<TSource> first,
	IAsyncEnumerable<TSource> second,
	IEqualityComparer<TSource> comparer,
	CancellationToken cancellationToken
)

```

#### Parameters

##### *first*
Type: [System.Linq.IAsyncQueryable][2]&lt;**TSource**>  

[Missing &lt;param name="first"/> documentation for "M:System.Linq.AsyncQueryable.SequenceEqual``1(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``0},System.Collections.Generic.IEqualityComparer{``0},System.Threading.CancellationToken)"]


##### *second*
Type: [System.Collections.Generic.IAsyncEnumerable][3]&lt;**TSource**>  

[Missing &lt;param name="second"/> documentation for "M:System.Linq.AsyncQueryable.SequenceEqual``1(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``0},System.Collections.Generic.IEqualityComparer{``0},System.Threading.CancellationToken)"]


##### *comparer*
Type: [System.Collections.Generic.IEqualityComparer][4]&lt;**TSource**>  

[Missing &lt;param name="comparer"/> documentation for "M:System.Linq.AsyncQueryable.SequenceEqual``1(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``0},System.Collections.Generic.IEqualityComparer{``0},System.Threading.CancellationToken)"]


##### *cancellationToken*
Type: [System.Threading.CancellationToken][5]  

[Missing &lt;param name="cancellationToken"/> documentation for "M:System.Linq.AsyncQueryable.SequenceEqual``1(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``0},System.Collections.Generic.IEqualityComparer{``0},System.Threading.CancellationToken)"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.AsyncQueryable.SequenceEqual``1(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``0},System.Collections.Generic.IEqualityComparer{``0},System.Threading.CancellationToken)"]


#### Return Value
Type: [Task][6]&lt;[Boolean][7]>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncQueryable.SequenceEqual``1(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``0},System.Collections.Generic.IEqualityComparer{``0},System.Threading.CancellationToken)"]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IAsyncQueryable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][8] or [Extension Methods (C# Programming Guide)][9].

See Also
--------

#### Reference
[AsyncQueryable Class][10]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: ../IAsyncQueryable_1/README.md
[3]: ../../System.Collections.Generic/IAsyncEnumerable_1/README.md
[4]: http://msdn.microsoft.com/en-us/library/ms132151
[5]: http://msdn.microsoft.com/en-us/library/dd384802
[6]: http://msdn.microsoft.com/en-us/library/dd321424
[7]: http://msdn.microsoft.com/en-us/library/a28wyd50
[8]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[9]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[10]: README.md