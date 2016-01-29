AsyncQueryable.Zip&lt;TFirst, TSecond, TResult> Method
======================================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncQueryable.Zip``3(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``1,``2}})"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll)

Syntax
------

```csharp
public static IAsyncQueryable<TResult> Zip<TFirst, TSecond, TResult>(
	this IAsyncQueryable<TFirst> first,
	IAsyncEnumerable<TSecond> second,
	Expression<Func<TFirst, TSecond, TResult>> selector
)

```

#### Parameters

##### *first*
Type: [System.Linq.IAsyncQueryable][2]&lt;**TFirst**>  

[Missing &lt;param name="first"/> documentation for "M:System.Linq.AsyncQueryable.Zip``3(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``1,``2}})"]


##### *second*
Type: [System.Collections.Generic.IAsyncEnumerable][3]&lt;**TSecond**>  

[Missing &lt;param name="second"/> documentation for "M:System.Linq.AsyncQueryable.Zip``3(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``1,``2}})"]


##### *selector*
Type: [System.Linq.Expressions.Expression][4]&lt;[Func][5]&lt;**TFirst**, **TSecond**, **TResult**>>  

[Missing &lt;param name="selector"/> documentation for "M:System.Linq.AsyncQueryable.Zip``3(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``1,``2}})"]


#### Type Parameters

##### *TFirst*

[Missing &lt;typeparam name="TFirst"/> documentation for "M:System.Linq.AsyncQueryable.Zip``3(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``1,``2}})"]


##### *TSecond*

[Missing &lt;typeparam name="TSecond"/> documentation for "M:System.Linq.AsyncQueryable.Zip``3(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``1,``2}})"]


##### *TResult*

[Missing &lt;typeparam name="TResult"/> documentation for "M:System.Linq.AsyncQueryable.Zip``3(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``1,``2}})"]


#### Return Value
Type: [IAsyncQueryable][2]&lt;**TResult**>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncQueryable.Zip``3(System.Linq.IAsyncQueryable{``0},System.Collections.Generic.IAsyncEnumerable{``1},System.Linq.Expressions.Expression{System.Func{``0,``1,``2}})"]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IAsyncQueryable][2]&lt;**TFirst**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][6] or [Extension Methods (C# Programming Guide)][7].

See Also
--------

#### Reference
[AsyncQueryable Class][8]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: ../IAsyncQueryable_1/README.md
[3]: ../../System.Collections.Generic/IAsyncEnumerable_1/README.md
[4]: http://msdn.microsoft.com/en-us/library/bb335710
[5]: http://msdn.microsoft.com/en-us/library/bb534647
[6]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[7]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[8]: README.md