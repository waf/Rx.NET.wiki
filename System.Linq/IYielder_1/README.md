IYielder&lt;T> Interface
========================
Interface for yielding elements to enumerator.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public interface IYielder<in T>

```

#### Type Parameters

##### *T*
Type of the elements yielded to an enumerator.

The **IYielder<T>** type exposes the following members.


Methods
-------

                 | Name        | Description                       
---------------- | ----------- | --------------------------------- 
![Public method] | [Break][2]  | Stops the enumeration.            
![Public method] | [Return][3] | Yields a value to the enumerator. 


See Also
--------

#### Reference
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: Break.md
[3]: Return.md
[Public method]: ../../_icons/pubmethod.gif "Public method"