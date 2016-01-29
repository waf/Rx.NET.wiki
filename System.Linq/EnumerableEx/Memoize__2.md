EnumerableEx.Memoize&lt;TSource, TResult> Method (IEnumerable&lt;TSource>, Func&lt;IEnumerable&lt;TSource>, IEnumerable&lt;TResult>>)
=====================================================================================================================================
Memoizes the source sequence within a selector function where each enumerator can get access to all of the sequence's elements without causing multiple enumerations over the source.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static IEnumerable<TResult> Memoize<TSource, TResult>(
	this IEnumerable<TSource> source,
	Func<IEnumerable<TSource>, IEnumerable<TResult>> selector
)

```

#### Parameters

##### *source*
Type: [System.Collections.Generic.IEnumerable][2]&lt;**TSource**>  
Source sequence.

##### *selector*
Type: [System.Func][3]&lt;[IEnumerable][2]&lt;**TSource**>, [IEnumerable][2]&lt;**TResult**>>  
Selector function with memoized access to the source sequence for each enumerator.

#### Type Parameters

##### *TSource*
Source sequence element type.

##### *TResult*
Result sequence element type.

#### Return Value
Type: [IEnumerable][2]&lt;**TResult**>  
Sequence resulting from applying the selector function to the memoized view over the source sequence.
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