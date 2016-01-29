IAsyncQueryProvider Interface
=============================
Represents a query provider for asynchronous enumerable sequences.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll)

Syntax
------

```csharp
public interface IAsyncQueryProvider
```

The **IAsyncQueryProvider** type exposes the following members.


Methods
-------

                 | Name                          | Description                                                                                    
---------------- | ----------------------------- | ---------------------------------------------------------------------------------------------- 
![Public method] | [CreateQuery&lt;TElement>][2] | Creates a new asynchronous enumerable sequence represented by an expression tree.              
![Public method] | [ExecuteAsync&lt;TResult>][3] | Executes an expression tree representing a computation over asynchronous enumerable sequences. 


See Also
--------

#### Reference
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: CreateQuery__1.md
[3]: ExecuteAsync__1.md
[Public method]: ../../_icons/pubmethod.gif "Public method"