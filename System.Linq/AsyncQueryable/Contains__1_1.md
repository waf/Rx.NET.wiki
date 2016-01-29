AsyncQueryable.Contains&lt;TSource> Method (IAsyncQueryable&lt;TSource>, TSource, IEqualityComparer&lt;TSource>)
================================================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncQueryable.Contains``1(System.Linq.IAsyncQueryable{``0},``0,System.Collections.Generic.IEqualityComparer{``0})"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll)

Syntax
------

```csharp
public static Task<bool> Contains<TSource>(
	this IAsyncQueryable<TSource> source,
	TSource value,
	IEqualityComparer<TSource> comparer
)

```

#### Parameters

##### *source*
Type: [System.Linq.IAsyncQueryable][2]&lt;**TSource**>  

[Missing &lt;param name="source"/> documentation for "M:System.Linq.AsyncQueryable.Contains``1(System.Linq.IAsyncQueryable{``0},``0,System.Collections.Generic.IEqualityComparer{``0})"]


##### *value*
Type: **TSource**  

[Missing &lt;param name="value"/> documentation for "M:System.Linq.AsyncQueryable.Contains``1(System.Linq.IAsyncQueryable{``0},``0,System.Collections.Generic.IEqualityComparer{``0})"]


##### *comparer*
Type: [System.Collections.Generic.IEqualityComparer][3]&lt;**TSource**>  

[Missing &lt;param name="comparer"/> documentation for "M:System.Linq.AsyncQueryable.Contains``1(System.Linq.IAsyncQueryable{``0},``0,System.Collections.Generic.IEqualityComparer{``0})"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.AsyncQueryable.Contains``1(System.Linq.IAsyncQueryable{``0},``0,System.Collections.Generic.IEqualityComparer{``0})"]


#### Return Value
Type: [Task][4]&lt;[Boolean][5]>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncQueryable.Contains``1(System.Linq.IAsyncQueryable{``0},``0,System.Collections.Generic.IEqualityComparer{``0})"]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IAsyncQueryable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][6] or [Extension Methods (C# Programming Guide)][7].

See Also
--------

#### Reference
[AsyncQueryable Class][8]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: ../IAsyncQueryable_1/README.md
[3]: http://msdn.microsoft.com/en-us/library/ms132151
[4]: http://msdn.microsoft.com/en-us/library/dd321424
[5]: http://msdn.microsoft.com/en-us/library/a28wyd50
[6]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[7]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[8]: README.md