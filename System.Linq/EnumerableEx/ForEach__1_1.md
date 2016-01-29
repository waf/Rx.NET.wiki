EnumerableEx.ForEach&lt;TSource> Method (IEnumerable&lt;TSource>, Action&lt;TSource, Int32>)
============================================================================================
Enumerates the sequence and invokes the given action for each value in the sequence.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static void ForEach<TSource>(
	this IEnumerable<TSource> source,
	Action<TSource, int> onNext
)

```

#### Parameters

##### *source*
Type: [System.Collections.Generic.IEnumerable][2]&lt;**TSource**>  
Source sequence.

##### *onNext*
Type: [System.Action][3]&lt;**TSource**, [Int32][4]>  
Action to invoke for each element.

#### Type Parameters

##### *TSource*
Source sequence element type.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IEnumerable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][5] or [Extension Methods (C# Programming Guide)][6].

See Also
--------

#### Reference
[EnumerableEx Class][7]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/9eekhta0
[3]: http://msdn.microsoft.com/en-us/library/bb549311
[4]: http://msdn.microsoft.com/en-us/library/td2s409d
[5]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[6]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[7]: README.md