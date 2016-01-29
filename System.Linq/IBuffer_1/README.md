IBuffer&lt;T> Interface
=======================
Represents a buffer exposing a shared view over an underlying enumerable sequence.

**Namespace:** [System.Linq][1]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public interface IBuffer<out T> : IEnumerable<T>, 
	IEnumerable, IDisposable

```

#### Type Parameters

##### *T*
Element type.

The **IBuffer<T>** type exposes the following members.


Methods
-------

                 | Name               | Description                                                                                                                                 
---------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- 
![Public method] | [Dispose][2]       | Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. (Inherited from [IDisposable][3].) 
![Public method] | [GetEnumerator][4] | Returns an enumerator that iterates through the collection. (Inherited from [IEnumerable][5]&lt;**T**>.)                                    


Extension Methods
-----------------

                                          | Name                                                                                     | Description                                                                                                                                                                                                                                            
----------------------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ 
![Public Extension Method]                | [Buffer&lt;T>(Int32)][6]                                                                 | Overloaded. Generates a sequence of non-overlapping adjacent buffers over the source sequence. (Defined by [EnumerableEx][7].)                                                                                                                         
![Public Extension Method]                | [Buffer&lt;T>(Int32, Int32)][8]                                                          | Overloaded. Generates a sequence of buffers over the source sequence, with specified length and possible overlap. (Defined by [EnumerableEx][7].)                                                                                                      
![Public Extension Method]                | [Catch&lt;T>(IEnumerable&lt;T>)][9]                                                      | Overloaded. Creates a sequence that returns the elements of the first sequence, switching to the second in case of an error. (Defined by [EnumerableEx][7].)                                                                                           
![Public Extension Method]                | [Catch&lt;T, TException>(Func&lt;TException, IEnumerable&lt;T>>)][10]                    | Overloaded. Creates a sequence that corresponds to the source sequence, concatenating it with the sequence resulting from calling an exception handler function in case of an error. (Defined by [EnumerableEx][7].)                                   
![Public Extension Method]                | [Distinct&lt;T, TKey>(Func&lt;T, TKey>)][11]                                             | Overloaded. Returns elements with a distinct key value by using the default equality comparer to compare key values. (Defined by [EnumerableEx][7].)                                                                                                   
![Public Extension Method]                | [Distinct&lt;T, TKey>(Func&lt;T, TKey>, IEqualityComparer&lt;TKey>)][12]                 | Overloaded. Returns elements with a distinct key value by using the specified equality comparer to compare key values. (Defined by [EnumerableEx][7].)                                                                                                 
![Public Extension Method]                | [DistinctUntilChanged&lt;T>()][13]                                                       | Overloaded. Returns consecutive distinct elements by using the default equality comparer to compare values. (Defined by [EnumerableEx][7].)                                                                                                            
![Public Extension Method]                | [DistinctUntilChanged&lt;T>(IEqualityComparer&lt;T>)][14]                                | Overloaded. Returns consecutive distinct elements by using the specified equality comparer to compare values. (Defined by [EnumerableEx][7].)                                                                                                          
![Public Extension Method]                | [DistinctUntilChanged&lt;T, TKey>(Func&lt;T, TKey>)][15]                                 | Overloaded. Returns consecutive distinct elements based on a key value by using the specified equality comparer to compare key values. (Defined by [EnumerableEx][7].)                                                                                 
![Public Extension Method]                | [DistinctUntilChanged&lt;T, TKey>(Func&lt;T, TKey>, IEqualityComparer&lt;TKey>)][16]     | Overloaded. Returns consecutive distinct elements based on a key value by using the specified equality comparer to compare key values. (Defined by [EnumerableEx][7].)                                                                                 
![Public Extension Method]                | [Do&lt;T>(Action&lt;T>)][17]                                                             | Overloaded. Lazily invokes an action for each value in the sequence. (Defined by [EnumerableEx][7].)                                                                                                                                                   
![Public Extension Method]                | [Do&lt;T>(IObserver&lt;T>)][18]                                                          | Overloaded. Lazily invokes observer methods for each value in the sequence, and upon successful or exceptional termination. (Defined by [EnumerableEx][7].)                                                                                            
![Public Extension Method]                | [Do&lt;T>(Action&lt;T>, Action)][19]                                                     | Overloaded. Lazily invokes an action for each value in the sequence, and executes an action for successful termination. (Defined by [EnumerableEx][7].)                                                                                                
![Public Extension Method]                | [Do&lt;T>(Action&lt;T>, Action&lt;Exception>)][20]                                       | Overloaded. Lazily invokes an action for each value in the sequence, and executes an action upon exceptional termination. (Defined by [EnumerableEx][7].)                                                                                              
![Public Extension Method]                | [Do&lt;T>(Action&lt;T>, Action&lt;Exception>, Action)][21]                               | Overloaded. Lazily invokes an action for each value in the sequence, and executes an action upon successful or exceptional termination. (Defined by [EnumerableEx][7].)                                                                                
![Public Extension Method]                | [DoWhile&lt;T>][22]                                                                      | Generates an enumerable sequence by repeating a source sequence as long as the given loop postcondition holds. (Defined by [EnumerableEx][7].)                                                                                                         
![Public Extension Method]                | [Expand&lt;T>][23]                                                                       | Expands the sequence by recursively applying a selector function. (Defined by [EnumerableEx][7].)                                                                                                                                                      
![Public Extension Method]                | [Finally&lt;T>][24]                                                                      | Creates a sequence whose termination or disposal of an enumerator causes a finally action to be executed. (Defined by [EnumerableEx][7].)                                                                                                              
![Public Extension Method]                | [ForEach&lt;T>(Action&lt;T>)][25]                                                        | Overloaded. Enumerates the sequence and invokes the given action for each value in the sequence. (Defined by [EnumerableEx][7].)                                                                                                                       
![Public Extension Method]                | [ForEach&lt;T>(Action&lt;T, Int32>)][26]                                                 | Overloaded. Enumerates the sequence and invokes the given action for each value in the sequence. (Defined by [EnumerableEx][7].)                                                                                                                       
![Public Extension Method]                | [Hide&lt;T>][27]                                                                         | Hides the enumerable sequence object identity. (Defined by [EnumerableEx][7].)                                                                                                                                                                         
![Public Extension Method]                | [IgnoreElements&lt;T>][28]                                                               | Ignores all elements in the source sequence. (Defined by [EnumerableEx][7].)                                                                                                                                                                           
![Public Extension Method]                | [IsEmpty&lt;T>][29]                                                                      | Determines whether an enumerable sequence is empty. (Defined by [EnumerableEx][7].)                                                                                                                                                                    
![Public Extension Method]                | [Max&lt;T>][30]                                                                          | Returns the maximum value in the enumerable sequence by using the specified comparer to compare values. (Defined by [EnumerableEx][7].)                                                                                                                
![Public Extension Method]                | [MaxBy&lt;T, TKey>(Func&lt;T, TKey>)][31]                                                | Overloaded. Returns the elements with the maximum key value by using the default comparer to compare key values. (Defined by [EnumerableEx][7].)                                                                                                       
![Public Extension Method]                | [MaxBy&lt;T, TKey>(Func&lt;T, TKey>, IComparer&lt;TKey>)][32]                            | Overloaded. Returns the elements with the minimum key value by using the specified comparer to compare key values. (Defined by [EnumerableEx][7].)                                                                                                     
![Public Extension Method]![Code example] | [Memoize&lt;T>()][33]                                                                    | Overloaded. Creates a buffer with a view over the source sequence, causing each enumerator to obtain access to all of the sequence's elements without causing multiple enumerations over the source. (Defined by [EnumerableEx][7].)                   
![Public Extension Method]                | [Memoize&lt;T>(Int32)][34]                                                               | Overloaded. Creates a buffer with a view over the source sequence, causing a specified number of enumerators to obtain access to all of the sequence's elements without causing multiple enumerations over the source. (Defined by [EnumerableEx][7].) 
![Public Extension Method]                | [Memoize&lt;T, TResult>(Func&lt;IEnumerable&lt;T>, IEnumerable&lt;TResult>>)][35]        | Overloaded. Memoizes the source sequence within a selector function where each enumerator can get access to all of the sequence's elements without causing multiple enumerations over the source. (Defined by [EnumerableEx][7].)                      
![Public Extension Method]                | [Memoize&lt;T, TResult>(Int32, Func&lt;IEnumerable&lt;T>, IEnumerable&lt;TResult>>)][36] | Overloaded. Memoizes the source sequence within a selector function where a specified number of enumerators can get access to all of the sequence's elements without causing multiple enumerations over the source. (Defined by [EnumerableEx][7].)    
![Public Extension Method]                | [Min&lt;T>][37]                                                                          | Returns the minimum value in the enumerable sequence by using the specified comparer to compare values. (Defined by [EnumerableEx][7].)                                                                                                                
![Public Extension Method]                | [MinBy&lt;T, TKey>(Func&lt;T, TKey>)][38]                                                | Overloaded. Returns the elements with the minimum key value by using the default comparer to compare key values. (Defined by [EnumerableEx][7].)                                                                                                       
![Public Extension Method]                | [MinBy&lt;T, TKey>(Func&lt;T, TKey>, IComparer&lt;TKey>)][39]                            | Overloaded. Returns the elements with the minimum key value by using the specified comparer to compare key values. (Defined by [EnumerableEx][7].)                                                                                                     
![Public Extension Method]                | [OnErrorResumeNext&lt;T>][40]                                                            | Creates a sequence that concatenates both given sequences, regardless of whether an error occurs. (Defined by [EnumerableEx][7].)                                                                                                                      
![Public Extension Method]![Code example] | [Publish&lt;T>()][41]                                                                    | Overloaded. Creates a buffer with a view over the source sequence, causing each enumerator to obtain access to the remainder of the sequence from the current index in the buffer. (Defined by [EnumerableEx][7].)                                     
![Public Extension Method]                | [Publish&lt;T, TResult>(Func&lt;IEnumerable&lt;T>, IEnumerable&lt;TResult>>)][42]        | Overloaded. Publishes the source sequence within a selector function where each enumerator can obtain a view over a tail of the source sequence. (Defined by [EnumerableEx][7].)                                                                       
![Public Extension Method]                | [Repeat&lt;T>()][43]                                                                     | Overloaded. Repeats and concatenates the source sequence infinitely. (Defined by [EnumerableEx][7].)                                                                                                                                                   
![Public Extension Method]                | [Repeat&lt;T>(Int32)][44]                                                                | Overloaded. Repeats and concatenates the source sequence the given number of times. (Defined by [EnumerableEx][7].)                                                                                                                                    
![Public Extension Method]                | [Retry&lt;T>()][45]                                                                      | Overloaded. Creates a sequence that retries enumerating the source sequence as long as an error occurs. (Defined by [EnumerableEx][7].)                                                                                                                
![Public Extension Method]                | [Retry&lt;T>(Int32)][46]                                                                 | Overloaded. Creates a sequence that retries enumerating the source sequence as long as an error occurs, with the specified maximum number of retries. (Defined by [EnumerableEx][7].)                                                                  
![Public Extension Method]                | [Scan&lt;T>(Func&lt;T, T, T>)][47]                                                       | Overloaded. Generates a sequence of accumulated values by scanning the source sequence and applying an accumulator function. (Defined by [EnumerableEx][7].)                                                                                           
![Public Extension Method]                | [Scan&lt;T, TAccumulate>(TAccumulate, Func&lt;TAccumulate, T, TAccumulate>)][48]         | Overloaded. Generates a sequence of accumulated values by scanning the source sequence and applying an accumulator function. (Defined by [EnumerableEx][7].)                                                                                           
![Public Extension Method]                | [SelectMany&lt;T, TOther>][49]                                                           | Projects each element of a sequence to an given sequence and flattens the resulting sequences into one sequence. (Defined by [EnumerableEx][7].)                                                                                                       
![Public Extension Method]![Code example] | [Share&lt;T>()][50]                                                                      | Overloaded. Creates a buffer with a shared view over the source sequence, causing each enumerator to fetch the next element from the source sequence. (Defined by [EnumerableEx][7].)                                                                  
![Public Extension Method]                | [Share&lt;T, TResult>(Func&lt;IEnumerable&lt;T>, IEnumerable&lt;TResult>>)][51]          | Overloaded. Shares the source sequence within a selector function where each enumerator can fetch the next element from the source sequence. (Defined by [EnumerableEx][7].)                                                                           
![Public Extension Method]                | [SkipLast&lt;T>][52]                                                                     | Bypasses a specified number of contiguous elements from the end of the sequence and returns the remaining elements. (Defined by [EnumerableEx][7].)                                                                                                    
![Public Extension Method]                | [StartWith&lt;T>][53]                                                                    | Returns the source sequence prefixed with the specified value. (Defined by [EnumerableEx][7].)                                                                                                                                                         
![Public Extension Method]                | [TakeLast&lt;T>][54]                                                                     | Returns a specified number of contiguous elements from the end of the sequence. (Defined by [EnumerableEx][7].)                                                                                                                                        
![Public Extension Method]                | [ToAsyncEnumerable&lt;T>][55]                                                            | (Defined by [AsyncEnumerable][56].)                                                                                                                                                                                                                    


See Also
--------

#### Reference
[System.Linq Namespace][1]  

[1]: ../README.md
[2]: http://msdn.microsoft.com/en-us/library/es4s3w1d
[3]: http://msdn.microsoft.com/en-us/library/aax125c9
[4]: http://msdn.microsoft.com/en-us/library/s793z9y2
[5]: http://msdn.microsoft.com/en-us/library/9eekhta0
[6]: ../EnumerableEx/Buffer__1.md
[7]: ../EnumerableEx/README.md
[8]: ../EnumerableEx/Buffer__1_1.md
[9]: ../EnumerableEx/Catch__1_1.md
[10]: ../EnumerableEx/Catch__2.md
[11]: ../EnumerableEx/Distinct__2.md
[12]: ../EnumerableEx/Distinct__2_1.md
[13]: ../EnumerableEx/DistinctUntilChanged__1.md
[14]: ../EnumerableEx/DistinctUntilChanged__1_1.md
[15]: ../EnumerableEx/DistinctUntilChanged__2.md
[16]: ../EnumerableEx/DistinctUntilChanged__2_1.md
[17]: ../EnumerableEx/Do__1.md
[18]: ../EnumerableEx/Do__1_4.md
[19]: ../EnumerableEx/Do__1_1.md
[20]: ../EnumerableEx/Do__1_2.md
[21]: ../EnumerableEx/Do__1_3.md
[22]: ../EnumerableEx/DoWhile__1.md
[23]: ../EnumerableEx/Expand__1.md
[24]: ../EnumerableEx/Finally__1.md
[25]: ../EnumerableEx/ForEach__1.md
[26]: ../EnumerableEx/ForEach__1_1.md
[27]: ../EnumerableEx/Hide__1.md
[28]: ../EnumerableEx/IgnoreElements__1.md
[29]: ../EnumerableEx/IsEmpty__1.md
[30]: ../EnumerableEx/Max__1.md
[31]: ../EnumerableEx/MaxBy__2.md
[32]: ../EnumerableEx/MaxBy__2_1.md
[33]: ../EnumerableEx/Memoize__1.md
[34]: ../EnumerableEx/Memoize__1_1.md
[35]: ../EnumerableEx/Memoize__2.md
[36]: ../EnumerableEx/Memoize__2_1.md
[37]: ../EnumerableEx/Min__1.md
[38]: ../EnumerableEx/MinBy__2.md
[39]: ../EnumerableEx/MinBy__2_1.md
[40]: ../EnumerableEx/OnErrorResumeNext__1_1.md
[41]: ../EnumerableEx/Publish__1.md
[42]: ../EnumerableEx/Publish__2.md
[43]: ../EnumerableEx/Repeat__1.md
[44]: ../EnumerableEx/Repeat__1_1.md
[45]: ../EnumerableEx/Retry__1.md
[46]: ../EnumerableEx/Retry__1_1.md
[47]: ../EnumerableEx/Scan__1.md
[48]: ../EnumerableEx/Scan__2.md
[49]: ../EnumerableEx/SelectMany__2.md
[50]: ../EnumerableEx/Share__1.md
[51]: ../EnumerableEx/Share__2.md
[52]: ../EnumerableEx/SkipLast__1.md
[53]: ../EnumerableEx/StartWith__1.md
[54]: ../EnumerableEx/TakeLast__1.md
[55]: ../AsyncEnumerable/ToAsyncEnumerable__1.md
[56]: ../AsyncEnumerable/README.md
[Public method]: ../../_icons/pubmethod.gif "Public method"
[Public Extension Method]: ../../_icons/pubextension.gif "Public Extension Method"
[Code example]: ../../_icons/CodeExample.png "Code example"