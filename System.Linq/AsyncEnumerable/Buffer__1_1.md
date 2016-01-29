AsyncEnumerable.Buffer&lt;TSource> Method (IAsyncEnumerable&lt;TSource>, Int32, Int32)
======================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.AsyncEnumerable.Buffer``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Int32,System.Int32)"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async (in System.Interactive.Async.dll)

Syntax
------

```csharp
public static IAsyncEnumerable<IList<TSource>> Buffer<TSource>(
	this IAsyncEnumerable<TSource> source,
	int count,
	int skip
)

```

#### Parameters

##### *source*
Type: [System.Collections.Generic.IAsyncEnumerable][2]&lt;**TSource**>  

[Missing &lt;param name="source"/> documentation for "M:System.Linq.AsyncEnumerable.Buffer``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Int32,System.Int32)"]


##### *count*
Type: [System.Int32][3]  

[Missing &lt;param name="count"/> documentation for "M:System.Linq.AsyncEnumerable.Buffer``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Int32,System.Int32)"]


##### *skip*
Type: [System.Int32][3]  

[Missing &lt;param name="skip"/> documentation for "M:System.Linq.AsyncEnumerable.Buffer``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Int32,System.Int32)"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.AsyncEnumerable.Buffer``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Int32,System.Int32)"]


#### Return Value
Type: [IAsyncEnumerable][2]&lt;[IList][4]&lt;**TSource**>>  

[Missing &lt;returns> documentation for "M:System.Linq.AsyncEnumerable.Buffer``1(System.Collections.Generic.IAsyncEnumerable{``0},System.Int32,System.Int32)"]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IAsyncEnumerable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][5] or [Extension Methods (C# Programming Guide)][6].

See Also
--------

#### Reference
[AsyncEnumerable Class][7]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: ../../System.Collections.Generic/IAsyncEnumerable_1/README.md
[3]: http://msdn.microsoft.com/en-us/library/td2s409d
[4]: http://msdn.microsoft.com/en-us/library/5y536ey6
[5]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[6]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[7]: README.md