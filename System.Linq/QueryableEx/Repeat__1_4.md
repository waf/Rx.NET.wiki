QueryableEx.Repeat&lt;TResult> Method (IQueryProvider, TResult)
===============================================================
Generates a sequence by repeating the given value infinitely.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Providers (in System.Interactive.Providers.dll)

Syntax
------

```csharp
public static IEnumerable<TResult> Repeat<TResult>(
	this IQueryProvider provider,
	TResult value
)

```

#### Parameters

##### *provider*
Type: [System.Linq.IQueryProvider][2]  
Query provider.

##### *value*
Type: **TResult**  
Value to repreat in the resulting sequence.

#### Type Parameters

##### *TResult*
Result sequence element type.

#### Return Value
Type: [IEnumerable][3]&lt;**TResult**>  
Sequence repeating the given value infinitely.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IQueryProvider][2]. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][4] or [Extension Methods (C# Programming Guide)][5].

See Also
--------

#### Reference
[QueryableEx Class][6]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb535034
[3]: http://msdn.microsoft.com/en-us/library/9eekhta0
[4]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[5]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[6]: README.md