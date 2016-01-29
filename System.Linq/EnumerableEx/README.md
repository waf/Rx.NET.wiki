EnumerableEx Class
==================
Provides a set of additional static methods that allow querying enumerable sequences.


Inheritance Hierarchy
---------------------
[System.Object][1]  
  **System.Linq.EnumerableEx**  

**Namespace:** [System.Linq][2]  
**Assembly:** System.Interactive (in System.Interactive.dll)

Syntax
------

```csharp
public static class EnumerableEx
```

The **EnumerableEx** type exposes the following members.


Methods
-------

                                                | Name                                                                                                                          | Description                                                                                                                                                                                                
----------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- 
![Public method]![Static member]                | [Buffer&lt;TSource>(IEnumerable&lt;TSource>, Int32)][3]                                                                       | Generates a sequence of non-overlapping adjacent buffers over the source sequence.                                                                                                                         
![Public method]![Static member]                | [Buffer&lt;TSource>(IEnumerable&lt;TSource>, Int32, Int32)][4]                                                                | Generates a sequence of buffers over the source sequence, with specified length and possible overlap.                                                                                                      
![Public method]![Static member]                | [Case&lt;TValue, TResult>(Func&lt;TValue>, IDictionary&lt;TValue, IEnumerable&lt;TResult>>)][5]                               | Returns a sequence from a dictionary based on the result of evaluating a selector function.                                                                                                                
![Public method]![Static member]                | [Case&lt;TValue, TResult>(Func&lt;TValue>, IDictionary&lt;TValue, IEnumerable&lt;TResult>>, IEnumerable&lt;TResult>)][6]      | Returns a sequence from a dictionary based on the result of evaluating a selector function, also specifying a default sequence.                                                                            
![Public method]![Static member]                | [Catch&lt;TSource>(IEnumerable&lt;IEnumerable&lt;TSource>>)][7]                                                               | Creates a sequence by concatenating source sequences until a source sequence completes successfully.                                                                                                       
![Public method]![Static member]                | [Catch&lt;TSource>(IEnumerable&lt;TSource>[])][8]                                                                             | Creates a sequence by concatenating source sequences until a source sequence completes successfully.                                                                                                       
![Public method]![Static member]                | [Catch&lt;TSource>(IEnumerable&lt;TSource>, IEnumerable&lt;TSource>)][9]                                                      | Creates a sequence that returns the elements of the first sequence, switching to the second in case of an error.                                                                                           
![Public method]![Static member]                | [Catch&lt;TSource, TException>(IEnumerable&lt;TSource>, Func&lt;TException, IEnumerable&lt;TSource>>)][10]                    | Creates a sequence that corresponds to the source sequence, concatenating it with the sequence resulting from calling an exception handler function in case of an error.                                   
![Public method]![Static member]                | [Concat&lt;TSource>(IEnumerable&lt;IEnumerable&lt;TSource>>)][11]                                                             | Concatenates the input sequences.                                                                                                                                                                          
![Public method]![Static member]                | [Concat&lt;TSource>(IEnumerable&lt;TSource>[])][12]                                                                           | Concatenates the input sequences.                                                                                                                                                                          
![Public method]![Static member]                | [Create&lt;TResult>(Func&lt;IEnumerator&lt;TResult>>)][13]                                                                    | Creates an enumerable sequence based on an enumerator factory function.                                                                                                                                    
![Public method]![Static member]                | [Create&lt;T>(Action&lt;IYielder&lt;T>>)][14]                                                                                 | Creates an enumerable sequence based on an asynchronous method that provides a yielder.                                                                                                                    
![Public method]![Static member]                | [Defer&lt;TResult>][15]                                                                                                       | Creates an enumerable sequence based on an enumerable factory function.                                                                                                                                    
![Public method]![Static member]                | [Distinct&lt;TSource, TKey>(IEnumerable&lt;TSource>, Func&lt;TSource, TKey>)][16]                                             | Returns elements with a distinct key value by using the default equality comparer to compare key values.                                                                                                   
![Public method]![Static member]                | [Distinct&lt;TSource, TKey>(IEnumerable&lt;TSource>, Func&lt;TSource, TKey>, IEqualityComparer&lt;TKey>)][17]                 | Returns elements with a distinct key value by using the specified equality comparer to compare key values.                                                                                                 
![Public method]![Static member]                | [DistinctUntilChanged&lt;TSource>(IEnumerable&lt;TSource>)][18]                                                               | Returns consecutive distinct elements by using the default equality comparer to compare values.                                                                                                            
![Public method]![Static member]                | [DistinctUntilChanged&lt;TSource>(IEnumerable&lt;TSource>, IEqualityComparer&lt;TSource>)][19]                                | Returns consecutive distinct elements by using the specified equality comparer to compare values.                                                                                                          
![Public method]![Static member]                | [DistinctUntilChanged&lt;TSource, TKey>(IEnumerable&lt;TSource>, Func&lt;TSource, TKey>)][20]                                 | Returns consecutive distinct elements based on a key value by using the specified equality comparer to compare key values.                                                                                 
![Public method]![Static member]                | [DistinctUntilChanged&lt;TSource, TKey>(IEnumerable&lt;TSource>, Func&lt;TSource, TKey>, IEqualityComparer&lt;TKey>)][21]     | Returns consecutive distinct elements based on a key value by using the specified equality comparer to compare key values.                                                                                 
![Public method]![Static member]                | [Do&lt;TSource>(IEnumerable&lt;TSource>, Action&lt;TSource>)][22]                                                             | Lazily invokes an action for each value in the sequence.                                                                                                                                                   
![Public method]![Static member]                | [Do&lt;TSource>(IEnumerable&lt;TSource>, IObserver&lt;TSource>)][23]                                                          | Lazily invokes observer methods for each value in the sequence, and upon successful or exceptional termination.                                                                                            
![Public method]![Static member]                | [Do&lt;TSource>(IEnumerable&lt;TSource>, Action&lt;TSource>, Action)][24]                                                     | Lazily invokes an action for each value in the sequence, and executes an action for successful termination.                                                                                                
![Public method]![Static member]                | [Do&lt;TSource>(IEnumerable&lt;TSource>, Action&lt;TSource>, Action&lt;Exception>)][25]                                       | Lazily invokes an action for each value in the sequence, and executes an action upon exceptional termination.                                                                                              
![Public method]![Static member]                | [Do&lt;TSource>(IEnumerable&lt;TSource>, Action&lt;TSource>, Action&lt;Exception>, Action)][26]                               | Lazily invokes an action for each value in the sequence, and executes an action upon successful or exceptional termination.                                                                                
![Public method]![Static member]                | [DoWhile&lt;TResult>][27]                                                                                                     | Generates an enumerable sequence by repeating a source sequence as long as the given loop postcondition holds.                                                                                             
![Public method]![Static member]                | [Expand&lt;TSource>][28]                                                                                                      | Expands the sequence by recursively applying a selector function.                                                                                                                                          
![Public method]![Static member]                | [Finally&lt;TSource>][29]                                                                                                     | Creates a sequence whose termination or disposal of an enumerator causes a finally action to be executed.                                                                                                  
![Public method]![Static member]                | [For&lt;TSource, TResult>][30]                                                                                                | Generates a sequence by enumerating a source sequence, mapping its elements on result sequences, and concatenating those sequences.                                                                        
![Public method]![Static member]                | [ForEach&lt;TSource>(IEnumerable&lt;TSource>, Action&lt;TSource>)][31]                                                        | Enumerates the sequence and invokes the given action for each value in the sequence.                                                                                                                       
![Public method]![Static member]                | [ForEach&lt;TSource>(IEnumerable&lt;TSource>, Action&lt;TSource, Int32>)][32]                                                 | Enumerates the sequence and invokes the given action for each value in the sequence.                                                                                                                       
![Public method]![Static member]                | [Generate&lt;TState, TResult>][33]                                                                                            | Generates a sequence by mimicking a for loop.                                                                                                                                                              
![Public method]![Static member]                | [Hide&lt;TSource>][34]                                                                                                        | Hides the enumerable sequence object identity.                                                                                                                                                             
![Public method]![Static member]                | [If&lt;TResult>(Func&lt;Boolean>, IEnumerable&lt;TResult>)][35]                                                               | Returns an enumerable sequence if the evaluation result of the given condition is true, otherwise returns an empty sequence.                                                                               
![Public method]![Static member]                | [If&lt;TResult>(Func&lt;Boolean>, IEnumerable&lt;TResult>, IEnumerable&lt;TResult>)][36]                                      | Returns an enumerable sequence based on the evaluation result of the given condition.                                                                                                                      
![Public method]![Static member]                | [IgnoreElements&lt;TSource>][37]                                                                                              | Ignores all elements in the source sequence.                                                                                                                                                               
![Public method]![Static member]                | [IsEmpty&lt;TSource>][38]                                                                                                     | Determines whether an enumerable sequence is empty.                                                                                                                                                        
![Public method]![Static member]                | [Max&lt;TSource>][39]                                                                                                         | Returns the maximum value in the enumerable sequence by using the specified comparer to compare values.                                                                                                    
![Public method]![Static member]                | [MaxBy&lt;TSource, TKey>(IEnumerable&lt;TSource>, Func&lt;TSource, TKey>)][40]                                                | Returns the elements with the maximum key value by using the default comparer to compare key values.                                                                                                       
![Public method]![Static member]                | [MaxBy&lt;TSource, TKey>(IEnumerable&lt;TSource>, Func&lt;TSource, TKey>, IComparer&lt;TKey>)][41]                            | Returns the elements with the minimum key value by using the specified comparer to compare key values.                                                                                                     
![Public method]![Static member]![Code example] | [Memoize&lt;TSource>(IEnumerable&lt;TSource>)][42]                                                                            | Creates a buffer with a view over the source sequence, causing each enumerator to obtain access to all of the sequence's elements without causing multiple enumerations over the source.                   
![Public method]![Static member]                | [Memoize&lt;TSource>(IEnumerable&lt;TSource>, Int32)][43]                                                                     | Creates a buffer with a view over the source sequence, causing a specified number of enumerators to obtain access to all of the sequence's elements without causing multiple enumerations over the source. 
![Public method]![Static member]                | [Memoize&lt;TSource, TResult>(IEnumerable&lt;TSource>, Func&lt;IEnumerable&lt;TSource>, IEnumerable&lt;TResult>>)][44]        | Memoizes the source sequence within a selector function where each enumerator can get access to all of the sequence's elements without causing multiple enumerations over the source.                      
![Public method]![Static member]                | [Memoize&lt;TSource, TResult>(IEnumerable&lt;TSource>, Int32, Func&lt;IEnumerable&lt;TSource>, IEnumerable&lt;TResult>>)][45] | Memoizes the source sequence within a selector function where a specified number of enumerators can get access to all of the sequence's elements without causing multiple enumerations over the source.    
![Public method]![Static member]                | [Min&lt;TSource>][46]                                                                                                         | Returns the minimum value in the enumerable sequence by using the specified comparer to compare values.                                                                                                    
![Public method]![Static member]                | [MinBy&lt;TSource, TKey>(IEnumerable&lt;TSource>, Func&lt;TSource, TKey>)][47]                                                | Returns the elements with the minimum key value by using the default comparer to compare key values.                                                                                                       
![Public method]![Static member]                | [MinBy&lt;TSource, TKey>(IEnumerable&lt;TSource>, Func&lt;TSource, TKey>, IComparer&lt;TKey>)][48]                            | Returns the elements with the minimum key value by using the specified comparer to compare key values.                                                                                                     
![Public method]![Static member]                | [OnErrorResumeNext&lt;TSource>(IEnumerable&lt;IEnumerable&lt;TSource>>)][49]                                                  | Creates a sequence that concatenates the given sequences, regardless of whether an error occurs in any of the sequences.                                                                                   
![Public method]![Static member]                | [OnErrorResumeNext&lt;TSource>(IEnumerable&lt;TSource>[])][50]                                                                | Creates a sequence that concatenates the given sequences, regardless of whether an error occurs in any of the sequences.                                                                                   
![Public method]![Static member]                | [OnErrorResumeNext&lt;TSource>(IEnumerable&lt;TSource>, IEnumerable&lt;TSource>)][51]                                         | Creates a sequence that concatenates both given sequences, regardless of whether an error occurs.                                                                                                          
![Public method]![Static member]![Code example] | [Publish&lt;TSource>(IEnumerable&lt;TSource>)][52]                                                                            | Creates a buffer with a view over the source sequence, causing each enumerator to obtain access to the remainder of the sequence from the current index in the buffer.                                     
![Public method]![Static member]                | [Publish&lt;TSource, TResult>(IEnumerable&lt;TSource>, Func&lt;IEnumerable&lt;TSource>, IEnumerable&lt;TResult>>)][53]        | Publishes the source sequence within a selector function where each enumerator can obtain a view over a tail of the source sequence.                                                                       
![Public method]![Static member]                | [Repeat&lt;TSource>(IEnumerable&lt;TSource>)][54]                                                                             | Repeats and concatenates the source sequence infinitely.                                                                                                                                                   
![Public method]![Static member]                | [Repeat&lt;TResult>(TResult)][55]                                                                                             | Generates a sequence by repeating the given value infinitely.                                                                                                                                              
![Public method]![Static member]                | [Repeat&lt;TSource>(IEnumerable&lt;TSource>, Int32)][56]                                                                      | Repeats and concatenates the source sequence the given number of times.                                                                                                                                    
![Public method]![Static member]                | [Repeat&lt;TResult>(TResult, Int32)][57]                                                                                      | Generates a sequence that contains one repeated value.                                                                                                                                                     
![Public method]![Static member]                | [Retry&lt;TSource>(IEnumerable&lt;TSource>)][58]                                                                              | Creates a sequence that retries enumerating the source sequence as long as an error occurs.                                                                                                                
![Public method]![Static member]                | [Retry&lt;TSource>(IEnumerable&lt;TSource>, Int32)][59]                                                                       | Creates a sequence that retries enumerating the source sequence as long as an error occurs, with the specified maximum number of retries.                                                                  
![Public method]![Static member]                | [Return&lt;TResult>][60]                                                                                                      | Returns a sequence with a single element.                                                                                                                                                                  
![Public method]![Static member]                | [Scan&lt;TSource>(IEnumerable&lt;TSource>, Func&lt;TSource, TSource, TSource>)][61]                                           | Generates a sequence of accumulated values by scanning the source sequence and applying an accumulator function.                                                                                           
![Public method]![Static member]                | [Scan&lt;TSource, TAccumulate>(IEnumerable&lt;TSource>, TAccumulate, Func&lt;TAccumulate, TSource, TAccumulate>)][62]         | Generates a sequence of accumulated values by scanning the source sequence and applying an accumulator function.                                                                                           
![Public method]![Static member]                | [SelectMany&lt;TSource, TOther>][63]                                                                                          | Projects each element of a sequence to an given sequence and flattens the resulting sequences into one sequence.                                                                                           
![Public method]![Static member]![Code example] | [Share&lt;TSource>(IEnumerable&lt;TSource>)][64]                                                                              | Creates a buffer with a shared view over the source sequence, causing each enumerator to fetch the next element from the source sequence.                                                                  
![Public method]![Static member]                | [Share&lt;TSource, TResult>(IEnumerable&lt;TSource>, Func&lt;IEnumerable&lt;TSource>, IEnumerable&lt;TResult>>)][65]          | Shares the source sequence within a selector function where each enumerator can fetch the next element from the source sequence.                                                                           
![Public method]![Static member]                | [SkipLast&lt;TSource>][66]                                                                                                    | Bypasses a specified number of contiguous elements from the end of the sequence and returns the remaining elements.                                                                                        
![Public method]![Static member]                | [StartWith&lt;TSource>][67]                                                                                                   | Returns the source sequence prefixed with the specified value.                                                                                                                                             
![Public method]![Static member]                | [TakeLast&lt;TSource>][68]                                                                                                    | Returns a specified number of contiguous elements from the end of the sequence.                                                                                                                            
![Public method]![Static member]                | [Throw&lt;TResult>][69]                                                                                                       | Returns a sequence that throws an exception upon enumeration.                                                                                                                                              
![Public method]![Static member]                | [Using&lt;TSource, TResource>][70]                                                                                            | Generates a sequence that's dependent on a resource object whose lifetime is determined by the sequence usage duration.                                                                                    
![Public method]![Static member]                | [While&lt;TResult>][71]                                                                                                       | Generates an enumerable sequence by repeating a source sequence as long as the given loop condition holds.                                                                                                 


See Also
--------

#### Reference
[System.Linq Namespace][2]  

[1]: http://msdn.microsoft.com/en-us/library/e5kfa45b
[2]: ../README.md
[3]: Buffer__1.md
[4]: Buffer__1_1.md
[5]: Case__2.md
[6]: Case__2_1.md
[7]: Catch__1.md
[8]: Catch__1_2.md
[9]: Catch__1_1.md
[10]: Catch__2.md
[11]: Concat__1.md
[12]: Concat__1_1.md
[13]: Create__1_1.md
[14]: Create__1.md
[15]: Defer__1.md
[16]: Distinct__2.md
[17]: Distinct__2_1.md
[18]: DistinctUntilChanged__1.md
[19]: DistinctUntilChanged__1_1.md
[20]: DistinctUntilChanged__2.md
[21]: DistinctUntilChanged__2_1.md
[22]: Do__1.md
[23]: Do__1_4.md
[24]: Do__1_1.md
[25]: Do__1_2.md
[26]: Do__1_3.md
[27]: DoWhile__1.md
[28]: Expand__1.md
[29]: Finally__1.md
[30]: For__2.md
[31]: ForEach__1.md
[32]: ForEach__1_1.md
[33]: Generate__2.md
[34]: Hide__1.md
[35]: If__1.md
[36]: If__1_1.md
[37]: IgnoreElements__1.md
[38]: IsEmpty__1.md
[39]: Max__1.md
[40]: MaxBy__2.md
[41]: MaxBy__2_1.md
[42]: Memoize__1.md
[43]: Memoize__1_1.md
[44]: Memoize__2.md
[45]: Memoize__2_1.md
[46]: Min__1.md
[47]: MinBy__2.md
[48]: MinBy__2_1.md
[49]: OnErrorResumeNext__1.md
[50]: OnErrorResumeNext__1_2.md
[51]: OnErrorResumeNext__1_1.md
[52]: Publish__1.md
[53]: Publish__2.md
[54]: Repeat__1.md
[55]: Repeat__1_2.md
[56]: Repeat__1_1.md
[57]: Repeat__1_3.md
[58]: Retry__1.md
[59]: Retry__1_1.md
[60]: Return__1.md
[61]: Scan__1.md
[62]: Scan__2.md
[63]: SelectMany__2.md
[64]: Share__1.md
[65]: Share__2.md
[66]: SkipLast__1.md
[67]: StartWith__1.md
[68]: TakeLast__1.md
[69]: Throw__1.md
[70]: Using__2.md
[71]: While__1.md
[Public method]: ../../_icons/pubmethod.gif "Public method"
[Static member]: ../../_icons/static.gif "Static member"
[Code example]: ../../_icons/CodeExample.png "Code example"