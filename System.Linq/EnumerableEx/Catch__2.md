EnumerableEx.Catch&lt;TSource, TException> Method (IEnumerable&lt;TSource>, Func&lt;TException, IEnumerable&lt;TSource>>)
=========================================================================================================================
Creates a sequence that corresponds to the source sequence, concatenating it with the sequence resulting from calling an exception handler function in case of an error.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static IEnumerable<TSource> Catch<TSource, TException>(
	this IEnumerable<TSource> source,
	Func<TException, IEnumerable<TSource>> handler
)
where TException : Exception

```

#### Parameters

##### *source*
Type: [System.Collections.Generic.IEnumerable][2]&lt;**TSource**>  
Source sequence.

##### *handler*
Type: [System.Func][3]&lt;**TException**, [IEnumerable][2]&lt;**TSource**>>  
Handler to invoke when an exception of the specified type occurs.

#### Type Parameters

##### *TSource*
Source sequence element type.

##### *TException*
Exception type to catch.

#### Return Value
Type: [IEnumerable][2]&lt;**TSource**>  
Source sequence, concatenated with an exception handler result sequence in case of an error.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IEnumerable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][4] or [Extension Methods (C# Programming Guide)][5].

See Also
--------

#### Reference
[EnumerableEx Class][6]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/9eekhta0
[3]: http://msdn.microsoft.com/en-us/library/bb549151
[4]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[5]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[6]: README.md