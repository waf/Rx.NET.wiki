AsyncQueryable.AsAsyncQueryable&lt;TElement> Method
===================================================
Converts the specified asynchronous enumerable sequence to an expression representation.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll)

Syntax
------

```csharp
public static IAsyncQueryable<TElement> AsAsyncQueryable<TElement>(
	this IAsyncEnumerable<TElement> source
)

```

#### Parameters

##### *source*
Type: [System.Collections.Generic.IAsyncEnumerable][2]&lt;**TElement**>  
The asynchronous enumerable sequence to represent using an expression tree.

#### Type Parameters

##### *TElement*
The type of the elements in the sequence.

#### Return Value
Type: [IAsyncQueryable][3]&lt;**TElement**>  
An asynchronous enumerable sequence using an expression tree to represent the specified asynchronous enumerable sequence.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IAsyncEnumerable][2]&lt;**TElement**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][4] or [Extension Methods (C# Programming Guide)][5].

See Also
--------

#### Reference
[AsyncQueryable Class][6]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: ../../System.Collections.Generic/IAsyncEnumerable_1/README.md
[3]: ../IAsyncQueryable_1/README.md
[4]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[5]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[6]: README.md