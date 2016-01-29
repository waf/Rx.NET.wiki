AsyncQueryable.SelectMany&lt;TSource, TResult> Method (IAsyncQueryable&lt;TSource>, Expression&lt;Func&lt;TSource, Int32, IAsyncEnumerable&lt;TResult>>>)
=========================================================================================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncQueryable.SelectMany``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}}})"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll)

Syntax
------

```csharp
public static IAsyncQueryable<TResult> SelectMany<TSource, TResult>(
	this IAsyncQueryable<TSource> source,
	Expression<Func<TSource, int, IAsyncEnumerable<TResult>>> selector
)

```

#### Parameters

##### *source*
Type: [System.Linq.IAsyncQueryable][2]&lt;**TSource**>  

[Missing &lt;param name="source"/> documentation for "M:System.Linq.AsyncQueryable.SelectMany``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}}})"]


##### *selector*
Type: [System.Linq.Expressions.Expression][3]&lt;[Func][4]&lt;**TSource**, [Int32][5], [IAsyncEnumerable][6]&lt;**TResult**>>>  

[Missing &lt;param name="selector"/> documentation for "M:System.Linq.AsyncQueryable.SelectMany``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}}})"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.AsyncQueryable.SelectMany``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}}})"]


##### *TResult*

[Missing &lt;typeparam name="TResult"/> documentation for "M:System.Linq.AsyncQueryable.SelectMany``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}}})"]


#### Return Value
Type: [IAsyncQueryable][2]&lt;**TResult**>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncQueryable.SelectMany``2(System.Linq.IAsyncQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Int32,System.Collections.Generic.IAsyncEnumerable{``1}}})"]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IAsyncQueryable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][7] or [Extension Methods (C# Programming Guide)][8].

See Also
--------

#### Reference
[AsyncQueryable Class][9]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: ../IAsyncQueryable_1/README.md
[3]: http://msdn.microsoft.com/en-us/library/bb335710
[4]: http://msdn.microsoft.com/en-us/library/bb534647
[5]: http://msdn.microsoft.com/en-us/library/td2s409d
[6]: ../../System.Collections.Generic/IAsyncEnumerable_1/README.md
[7]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[8]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[9]: README.md