IAwaiter Interface
==================

[Missing &lt;summary> documentation for "T:System.Linq.IAwaiter"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public interface IAwaiter : ICriticalNotifyCompletion, 
	INotifyCompletion
```

The **IAwaiter** type exposes the following members.


Properties
----------

                   | Name             | Description 
------------------ | ---------------- | ----------- 
![Public property] | [IsCompleted][2] |             


Methods
-------

                 | Name                   | Description                                                                                                                    
---------------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------ 
![Public method] | [GetResult][3]         |                                                                                                                                
![Public method] | [OnCompleted][4]       | Schedules the continuation action that's invoked when the instance completes. (Inherited from [INotifyCompletion][5].)         
![Public method] | [UnsafeOnCompleted][6] | Schedules the continuation action that's invoked when the instance completes. (Inherited from [ICriticalNotifyCompletion][7].) 


See Also
--------

#### Reference
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: IsCompleted.md
[3]: GetResult.md
[4]: http://msdn.microsoft.com/en-us/library/hh472343
[5]: http://msdn.microsoft.com/en-us/library/hh472348
[6]: http://msdn.microsoft.com/en-us/library/hh472345
[7]: http://msdn.microsoft.com/en-us/library/hh472362
[Public property]: ../../_icons/pubproperty.gif "Public property"
[Public method]: ../../_icons/pubmethod.gif "Public method"