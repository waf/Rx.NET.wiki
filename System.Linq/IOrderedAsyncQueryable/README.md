IOrderedAsyncQueryable Interface
================================
Ordered asynchronous enumerable sequence represented by an expression tree.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Async.Providers (in System.Interactive.Async.Providers.dll)

Syntax
------

```csharp
public interface IOrderedAsyncQueryable : IAsyncQueryable
```

The **IOrderedAsyncQueryable** type exposes the following members.


Properties
----------

                   | Name             | Description                                                                                  
------------------ | ---------------- | -------------------------------------------------------------------------------------------- 
![Public property] | [ElementType][2] | Gets the type of the elements in the sequence. (Inherited from [IAsyncQueryable][3].)        
![Public property] | [Expression][4]  | Gets the expression representing the sequence. (Inherited from [IAsyncQueryable][3].)        
![Public property] | [Provider][5]    | Gets the query provider used to execute the sequence. (Inherited from [IAsyncQueryable][3].) 


See Also
--------

#### Reference
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: ../IAsyncQueryable/ElementType.md
[3]: ../IAsyncQueryable/README.md
[4]: ../IAsyncQueryable/Expression.md
[5]: ../IAsyncQueryable/Provider.md
[Public property]: ../../_icons/pubproperty.gif "Public property"