QueryableEx.Empty&lt;TResult> Method (IQueryProvider)
=====================================================
Returns a sequence with no elements.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Providers (in System.Interactive.Providers.dll)

Syntax
------

```csharp
public static IQueryable<TResult> Empty<TResult>(
	this IQueryProvider provider
)

```

#### Parameters

##### *provider*
Type: [System.Linq.IQueryProvider][2]  
Query provider.

#### Type Parameters

##### *TResult*
Result sequence element type.

#### Return Value
Type: [IQueryable][3]&lt;**TResult**>  
Sequence with no elements.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IQueryProvider][2]. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][4] or [Extension Methods (C# Programming Guide)][5].

See Also
--------

#### Reference
[QueryableEx Class][6]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb535034
[3]: http://msdn.microsoft.com/en-us/library/bb351562
[4]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[5]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[6]: README.md