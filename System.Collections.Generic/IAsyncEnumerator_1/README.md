IAsyncEnumerator&lt;T> Interface
================================
Asynchronous version of the IEnumerator&lt;T> interface, allowing elements to be retrieved asynchronously.

**Namespace:** [System.Collections.Generic][1]  
**Assembly:** System.Interactive.Async (in System.Interactive.Async.dll)

Syntax
------

```csharp
public interface IAsyncEnumerator<out T> : IDisposable

```

#### Type Parameters

##### *T*
Element type.

The **IAsyncEnumerator<T>** type exposes the following members.


Properties
----------

                   | Name         | Description                                
------------------ | ------------ | ------------------------------------------ 
![Public property] | [Current][2] | Gets the current element in the iteration. 


Methods
-------

                 | Name          | Description                                                                                                                                 
---------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------- 
![Public method] | [Dispose][3]  | Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. (Inherited from [IDisposable][4].) 
![Public method] | [MoveNext][5] | Advances the enumerator to the next element in the sequence, returning the result asynchronously.                                           


Extension Methods
-----------------

                           | Name                | Description                                                                                                                          
-------------------------- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------ 
![Public Extension Method] | [MoveNext&lt;T>][6] | Advances the enumerator to the next element in the sequence, returning the result asynchronously. (Defined by [AsyncEnumerator][7].) 


See Also
--------

#### Reference
[System.Collections.Generic Namespace][1]  

[1]: ../README.md
[2]: Current.md
[3]: http://msdn.microsoft.com/en-us/library/es4s3w1d
[4]: http://msdn.microsoft.com/en-us/library/aax125c9
[5]: MoveNext.md
[6]: ../AsyncEnumerator/MoveNext__1.md
[7]: ../AsyncEnumerator/README.md
[Public property]: ../../_icons/pubproperty.gif "Public property"
[Public method]: ../../_icons/pubmethod.gif "Public method"
[Public Extension Method]: ../../_icons/pubextension.gif "Public Extension Method"