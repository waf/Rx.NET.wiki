EnumerableEx.Share&lt;TSource> Method (IEnumerable&lt;TSource>)
===============================================================
Creates a buffer with a shared view over the source sequence, causing each enumerator to fetch the next element from the source sequence.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static IBuffer<TSource> Share<TSource>(
	this IEnumerable<TSource> source
)

```

#### Parameters

##### *source*
Type: [System.Collections.Generic.IEnumerable][2]&lt;**TSource**>  
Source sequence.

#### Type Parameters

##### *TSource*
Source sequence element type.

#### Return Value
Type: [IBuffer][3]&lt;**TSource**>  
Buffer enabling each enumerator to retrieve elements from the shared source sequence.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IEnumerable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][4] or [Extension Methods (C# Programming Guide)][5].

Examples
--------
 var rng = Enumerable.Range(0, 10).Share(); var e1 = rng.GetEnumerator(); // Both e1 and e2 will consume elements from var e2 = rng.GetEnumerator(); // the source sequence. Assert.IsTrue(e1.MoveNext()); Assert.AreEqual(0, e1.Current); Assert.IsTrue(e1.MoveNext()); Assert.AreEqual(1, e1.Current); Assert.IsTrue(e2.MoveNext()); // e2 "steals" element 2 Assert.AreEqual(2, e2.Current); Assert.IsTrue(e1.MoveNext()); // e1 can't see element 2 Assert.AreEqual(3, e1.Current); 

See Also
--------

#### Reference
[EnumerableEx Class][6]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/9eekhta0
[3]: ../IBuffer_1/README.md
[4]: http://msdn.microsoft.com/en-us/library/bb384936.aspx
[5]: http://msdn.microsoft.com/en-us/library/bb383977.aspx
[6]: README.md