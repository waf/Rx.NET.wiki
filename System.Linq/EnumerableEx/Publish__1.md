EnumerableEx.Publish&lt;TSource> Method (IEnumerable&lt;TSource>)
=================================================================
Creates a buffer with a view over the source sequence, causing each enumerator to obtain access to the remainder of the sequence from the current index in the buffer.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static IBuffer<TSource> Publish<TSource>(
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
Buffer enabling each enumerator to retrieve elements from the shared source sequence, starting from the index at the point of obtaining the enumerator.
#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type [IEnumerable][2]&lt;**TSource**>. When you use instance method syntax to call this method, omit the first parameter. For more information, see [Extension Methods (Visual Basic)][4] or [Extension Methods (C# Programming Guide)][5].

Examples
--------
 var rng = Enumerable.Range(0, 10).Publish(); var e1 = rng.GetEnumerator(); // e1 has a view on the source starting from element 0 Assert.IsTrue(e1.MoveNext()); Assert.AreEqual(0, e1.Current); Assert.IsTrue(e1.MoveNext()); Assert.AreEqual(1, e1.Current); var e2 = rng.GetEnumerator(); Assert.IsTrue(e2.MoveNext()); // e2 has a view on the source starting from element 2 Assert.AreEqual(2, e2.Current); Assert.IsTrue(e1.MoveNext()); // e1 continues to enumerate over its view Assert.AreEqual(2, e1.Current); 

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