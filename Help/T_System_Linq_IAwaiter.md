# IAwaiter Interface
 

\[Missing <summary> documentation for "T:System.Linq.IAwaiter"\]

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive (in System.Interactive.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public interface IAwaiter : ICriticalNotifyCompletion, 
	INotifyCompletion
```

The IAwaiter type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_System_Linq_IAwaiter_IsCompleted">IsCompleted</a></td><td /></tr></table>&nbsp;
<a href="#iawaiter-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_System_Linq_IAwaiter_GetResult">GetResult</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh472343" target="_blank">OnCompleted</a></td><td>
Schedules the continuation action that's invoked when the instance completes.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh472348" target="_blank">INotifyCompletion</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh472345" target="_blank">UnsafeOnCompleted</a></td><td>
Schedules the continuation action that's invoked when the instance completes.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hh472362" target="_blank">ICriticalNotifyCompletion</a>.)</td></tr></table>&nbsp;
<a href="#iawaiter-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_System_Linq">System.Linq Namespace</a><br />