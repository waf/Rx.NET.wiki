IAsyncQueryProvider.CreateQuery&lt;TElement> Method
===================================================
Creates a new asynchronous enumerable sequence represented by an expression tree.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll)

Syntax
------

```csharp
IAsyncQueryable<TElement> CreateQuery<TElement>(
	Expression expression
)

```

#### Parameters

##### *expression*
Type: [System.Linq.Expressions.Expression][2]  
The expression tree representing the asynchronous enumerable sequence.

#### Type Parameters

##### *TElement*
The type of the elements in the sequence.

#### Return Value
Type: [IAsyncQueryable][3]&lt;**TElement**>  
Asynchronous enumerable sequence represented by the specified expression tree.

See Also
--------

#### Reference
[IAsyncQueryProvider Interface][4]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb356138
[3]: ../IAsyncQueryable_1/README.md
[4]: README.md