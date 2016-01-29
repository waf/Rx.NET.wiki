QueryableEx.Catch&lt;TSource, TException> Method (IEnumerable&lt;TSource>, Func&lt;TException, IEnumerable&lt;TSource>>)
========================================================================================================================

[Missing &lt;summary> documentation for "M:System.Linq.QueryableEx.Catch``2(System.Collections.Generic.IEnumerable{``0},System.Func{``1,System.Collections.Generic.IEnumerable{``0}})"]


**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive.Providers (in System.Interactive.Providers.dll)

Syntax
------

```csharp
public static IEnumerable<TSource> Catch<TSource, TException>(
	IEnumerable<TSource> source,
	Func<TException, IEnumerable<TSource>> handler
)
where TException : Exception

```

#### Parameters

##### *source*
Type: [System.Collections.Generic.IEnumerable][2]&lt;**TSource**>  

[Missing &lt;param name="source"/> documentation for "M:System.Linq.QueryableEx.Catch``2(System.Collections.Generic.IEnumerable{``0},System.Func{``1,System.Collections.Generic.IEnumerable{``0}})"]


##### *handler*
Type: [System.Func][3]&lt;**TException**, [IEnumerable][2]&lt;**TSource**>>  

[Missing &lt;param name="handler"/> documentation for "M:System.Linq.QueryableEx.Catch``2(System.Collections.Generic.IEnumerable{``0},System.Func{``1,System.Collections.Generic.IEnumerable{``0}})"]


#### Type Parameters

##### *TSource*

[Missing &lt;typeparam name="TSource"/> documentation for "M:System.Linq.QueryableEx.Catch``2(System.Collections.Generic.IEnumerable{``0},System.Func{``1,System.Collections.Generic.IEnumerable{``0}})"]


##### *TException*

[Missing &lt;typeparam name="TException"/> documentation for "M:System.Linq.QueryableEx.Catch``2(System.Collections.Generic.IEnumerable{``0},System.Func{``1,System.Collections.Generic.IEnumerable{``0}})"]


#### Return Value
Type: [IEnumerable][2]&lt;**TSource**>  

[Missing &lt;returns> documentation for "M:System.Linq.QueryableEx.Catch``2(System.Collections.Generic.IEnumerable{``0},System.Func{``1,System.Collections.Generic.IEnumerable{``0}})"]


See Also
--------

#### Reference
[QueryableEx Class][4]  
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/9eekhta0
[3]: http://msdn.microsoft.com/en-us/library/bb549151
[4]: README.md