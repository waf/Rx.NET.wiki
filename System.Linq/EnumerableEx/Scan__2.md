EnumerableEx.Scan&lt;TSource, TAccumulate> Method (IEnumerable&lt;TSource>, TAccumulate, Func&lt;TAccumulate, TSource, TAccumulate>)
====================================================================================================================================
Generates a sequence of accumulated values by scanning the source sequence and applying an accumulator function.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static IEnumerable<TAccumulate> Scan<TSource, TAccumulate>(
	this IEnumerable<TSource> source,
	TAccumulate seed,
	Func<TAccumulate, TSource, TAccumulate> accumulator
)

```

#### Parameters

##### *source*
Type: [System.Collections.Generic.IEnumerable][2]&lt;**TSource**>  
Source sequence.

##### *seed*
Type: **TAccumulate**  
Accumulator seed value.

##### *accumulator*
Type: [System.Func][3]&lt;**TAccumulate**, **TSource**, **TAccumulate**>  
Accumulation function to apply to the current accumulation value and each element of the sequence.

#### Type Parameters

##### *TSource*
Source sequence element type.

##### *TAccumulate*
Accumulation type.

#### Return Value
Type: [IEnumerable][2]&lt;**TAccumulate**>  
Sequence with all intermediate accumulation values resulting from scanning the sequence.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IEnumerable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][4] or [Extension Methods (C# Programming Guide)][5].

See Also
--------

#### Reference
[EnumerableEx Class][6]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/9eekhta0
[3]: http://msdn.microsoft.com/en-us/library/bb534647
[4]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[5]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[6]: README.md