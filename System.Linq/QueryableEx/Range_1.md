QueryableEx.Range Method (IQueryProvider, Int32, Int32)
=======================================================
Generates a sequence of integral numbers within a specified range.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Providers (in System.Interactive.Providers.dll)

Syntax
------

```csharp
public static IQueryable<int> Range(
	this IQueryProvider provider,
	int start,
	int count
)
```

#### Parameters

##### *provider*
Type: [System.Linq.IQueryProvider][2]  
Query provider.

##### *start*
Type: [System.Int32][3]  
The value of the first integer in the sequence.

##### *count*
Type: [System.Int32][3]  
The number of sequential integers to generate.

#### Return Value
Type: [IQueryable][4]&lt;[Int32][3]>  
Sequence that contains a range of sequential integral numbers.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IQueryProvider][2]. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][5] or [Extension Methods (C# Programming Guide)][6].

See Also
--------

#### Reference
[QueryableEx Class][7]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/bb535034
[3]: http://msdn.microsoft.com/en-us/library/td2s409d
[4]: http://msdn.microsoft.com/en-us/library/bb351562
[5]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[6]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[7]: README.md