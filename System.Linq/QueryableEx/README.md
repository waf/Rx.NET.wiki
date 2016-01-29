QueryableEx Class
=================
Provides a set of additional static methods that allow querying enumerable sequences.


Inheritance Hierarchy
---------------------
[System.Object][1]  
  **System.Linq.QueryableEx**  

**Namespace:** [System.Linq][2]  
**Assembly:** System.Interactive.Providers (in System.Interactive.Providers.dll)

Syntax
------

```csharp
public static class QueryableEx
```

The **QueryableEx** type exposes the following members.


Properties
----------

                                   | Name          | Description                        
---------------------------------- | ------------- | ---------------------------------- 
![Public property]![Static member] | [Provider][3] | Gets the local Queryable provider. 


Methods
-------

                                 | Name                                                                                                                                                                                 | Description                                                                                                                                                                                             
-------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- 
![Public method]![Static member] | [Buffer&lt;TSource>(IEnumerable&lt;TSource>, Int32)][4]                                                                                                                              |                                                                                                                                                                                                         
![Public method]![Static member] | [Buffer&lt;TSource>(IQueryable&lt;TSource>, Int32)][5]                                                                                                                               | Generates a sequence of non-overlapping adjacent buffers over the source sequence.                                                                                                                      
![Public method]![Static member] | [Buffer&lt;TSource>(IEnumerable&lt;TSource>, Int32, Int32)][6]                                                                                                                       |                                                                                                                                                                                                         
![Public method]![Static member] | [Buffer&lt;TSource>(IQueryable&lt;TSource>, Int32, Int32)][7]                                                                                                                        | Generates a sequence of buffers over the source sequence, with specified length and possible overlap.                                                                                                   
![Public method]![Static member] | [Case&lt;TValue, TResult>(Func&lt;TValue>, IDictionary&lt;TValue, IEnumerable&lt;TResult>>)][8]                                                                                      |                                                                                                                                                                                                         
![Public method]![Static member] | [Case&lt;TValue, TResult>(Func&lt;TValue>, IDictionary&lt;TValue, IEnumerable&lt;TResult>>, IEnumerable&lt;TResult>)][9]                                                             |                                                                                                                                                                                                         
![Public method]![Static member] | [Case&lt;TValue, TResult>(IQueryProvider, Expression&lt;Func&lt;TValue>>, IDictionary&lt;TValue, IEnumerable&lt;TResult>>)][10]                                                      | Returns a sequence from a dictionary based on the result of evaluating a selector function.                                                                                                             
![Public method]![Static member] | [Case&lt;TValue, TResult>(IQueryProvider, Expression&lt;Func&lt;TValue>>, IDictionary&lt;TValue, IEnumerable&lt;TResult>>, IEnumerable&lt;TResult>)][11]                             | Returns a sequence from a dictionary based on the result of evaluating a selector function, also specifying a default sequence.                                                                         
![Public method]![Static member] | [Catch&lt;TSource>(IEnumerable&lt;IEnumerable&lt;TSource>>)][12]                                                                                                                     |                                                                                                                                                                                                         
![Public method]![Static member] | [Catch&lt;TSource>(IEnumerable&lt;TSource>[])][13]                                                                                                                                   |                                                                                                                                                                                                         
![Public method]![Static member] | [Catch&lt;TSource>(IQueryable&lt;IEnumerable&lt;TSource>>)][14]                                                                                                                      | Creates a sequence by concatenating source sequences until a source sequence completes successfully.                                                                                                    
![Public method]![Static member] | [Catch&lt;TSource>(IEnumerable&lt;TSource>, IEnumerable&lt;TSource>)][15]                                                                                                            |                                                                                                                                                                                                         
![Public method]![Static member] | [Catch&lt;TSource>(IQueryable&lt;TSource>, IEnumerable&lt;TSource>)][16]                                                                                                             | Creates a sequence that returns the elements of the first sequence, switching to the second in case of an error.                                                                                        
![Public method]![Static member] | [Catch&lt;TSource>(IQueryProvider, IEnumerable&lt;TSource>[])][17]                                                                                                                   | Creates a sequence by concatenating source sequences until a source sequence completes successfully.                                                                                                    
![Public method]![Static member] | [Catch&lt;TSource, TException>(IEnumerable&lt;TSource>, Func&lt;TException, IEnumerable&lt;TSource>>)][18]                                                                           |                                                                                                                                                                                                         
![Public method]![Static member] | [Catch&lt;TSource, TException>(IQueryable&lt;TSource>, Expression&lt;Func&lt;TException, IEnumerable&lt;TSource>>>)][19]                                                             | Creates a sequence that corresponds to the source sequence, concatenating it with the sequence resulting from calling an exception handler function in case of an error.                                
![Public method]![Static member] | [Concat&lt;TSource>(IEnumerable&lt;IEnumerable&lt;TSource>>)][20]                                                                                                                    |                                                                                                                                                                                                         
![Public method]![Static member] | [Concat&lt;TSource>(IEnumerable&lt;TSource>[])][21]                                                                                                                                  |                                                                                                                                                                                                         
![Public method]![Static member] | [Concat&lt;TSource>(IQueryable&lt;IEnumerable&lt;TSource>>)][22]                                                                                                                     | Concatenates the input sequences.                                                                                                                                                                       
![Public method]![Static member] | [Concat&lt;TSource>(IQueryProvider, IEnumerable&lt;TSource>[])][23]                                                                                                                  | Concatenates the input sequences.                                                                                                                                                                       
![Public method]![Static member] | [Create&lt;TResult>(Func&lt;IEnumerator&lt;TResult>>)][24]                                                                                                                           |                                                                                                                                                                                                         
![Public method]![Static member] | [Create&lt;TResult>(IQueryProvider, Expression&lt;Func&lt;IEnumerator&lt;TResult>>>)][25]                                                                                            | Creates an enumerable sequence based on an enumerator factory function.                                                                                                                                 
![Public method]![Static member] | [Defer&lt;TResult>(Func&lt;IEnumerable&lt;TResult>>)][26]                                                                                                                            |                                                                                                                                                                                                         
![Public method]![Static member] | [Defer&lt;TResult>(IQueryProvider, Expression&lt;Func&lt;IEnumerable&lt;TResult>>>)][27]                                                                                             | Creates an enumerable sequence based on an enumerable factory function.                                                                                                                                 
![Public method]![Static member] | [Distinct&lt;TSource, TKey>(IEnumerable&lt;TSource>, Func&lt;TSource, TKey>)][28]                                                                                                    |                                                                                                                                                                                                         
![Public method]![Static member] | [Distinct&lt;TSource, TKey>(IQueryable&lt;TSource>, Expression&lt;Func&lt;TSource, TKey>>)][29]                                                                                      | Returns elements with a distinct key value by using the default equality comparer to compare key values.                                                                                                
![Public method]![Static member] | [Distinct&lt;TSource, TKey>(IEnumerable&lt;TSource>, Func&lt;TSource, TKey>, IEqualityComparer&lt;TKey>)][30]                                                                        |                                                                                                                                                                                                         
![Public method]![Static member] | [Distinct&lt;TSource, TKey>(IQueryable&lt;TSource>, Expression&lt;Func&lt;TSource, TKey>>, IEqualityComparer&lt;TKey>)][31]                                                          | Returns elements with a distinct key value by using the specified equality comparer to compare key values.                                                                                              
![Public method]![Static member] | [DistinctUntilChanged&lt;TSource>(IEnumerable&lt;TSource>)][32]                                                                                                                      |                                                                                                                                                                                                         
![Public method]![Static member] | [DistinctUntilChanged&lt;TSource>(IQueryable&lt;TSource>)][33]                                                                                                                       | Returns consecutive distinct elements by using the default equality comparer to compare values.                                                                                                         
![Public method]![Static member] | [DistinctUntilChanged&lt;TSource>(IEnumerable&lt;TSource>, IEqualityComparer&lt;TSource>)][34]                                                                                       |                                                                                                                                                                                                         
![Public method]![Static member] | [DistinctUntilChanged&lt;TSource>(IQueryable&lt;TSource>, IEqualityComparer&lt;TSource>)][35]                                                                                        | Returns consecutive distinct elements by using the specified equality comparer to compare values.                                                                                                       
![Public method]![Static member] | [DistinctUntilChanged&lt;TSource, TKey>(IEnumerable&lt;TSource>, Func&lt;TSource, TKey>)][36]                                                                                        |                                                                                                                                                                                                         
![Public method]![Static member] | [DistinctUntilChanged&lt;TSource, TKey>(IQueryable&lt;TSource>, Expression&lt;Func&lt;TSource, TKey>>)][37]                                                                          | Returns consecutive distinct elements based on a key value by using the specified equality comparer to compare key values.                                                                              
![Public method]![Static member] | [DistinctUntilChanged&lt;TSource, TKey>(IEnumerable&lt;TSource>, Func&lt;TSource, TKey>, IEqualityComparer&lt;TKey>)][38]                                                            |                                                                                                                                                                                                         
![Public method]![Static member] | [DistinctUntilChanged&lt;TSource, TKey>(IQueryable&lt;TSource>, Expression&lt;Func&lt;TSource, TKey>>, IEqualityComparer&lt;TKey>)][39]                                              | Returns consecutive distinct elements based on a key value by using the specified equality comparer to compare key values.                                                                              
![Public method]![Static member] | [Do&lt;TSource>(IEnumerable&lt;TSource>, Action&lt;TSource>)][40]                                                                                                                    |                                                                                                                                                                                                         
![Public method]![Static member] | [Do&lt;TSource>(IEnumerable&lt;TSource>, IObserver&lt;TSource>)][41]                                                                                                                 |                                                                                                                                                                                                         
![Public method]![Static member] | [Do&lt;TSource>(IQueryable&lt;TSource>, IObserver&lt;TSource>)][42]                                                                                                                  | Lazily invokes observer methods for each value in the sequence, and upon successful or exceptional termination.                                                                                         
![Public method]![Static member] | [Do&lt;TSource>(IQueryable&lt;TSource>, Expression&lt;Action&lt;TSource>>)][43]                                                                                                      | Lazily invokes an action for each value in the sequence.                                                                                                                                                
![Public method]![Static member] | [Do&lt;TSource>(IEnumerable&lt;TSource>, Action&lt;TSource>, Action)][44]                                                                                                            |                                                                                                                                                                                                         
![Public method]![Static member] | [Do&lt;TSource>(IEnumerable&lt;TSource>, Action&lt;TSource>, Action&lt;Exception>)][45]                                                                                              |                                                                                                                                                                                                         
![Public method]![Static member] | [Do&lt;TSource>(IQueryable&lt;TSource>, Expression&lt;Action&lt;TSource>>, Expression&lt;Action&lt;Exception>>)][46]                                                                 | Lazily invokes an action for each value in the sequence, and executes an action upon exceptional termination.                                                                                           
![Public method]![Static member] | [Do&lt;TSource>(IQueryable&lt;TSource>, Expression&lt;Action&lt;TSource>>, Expression&lt;Action>)][47]                                                                               | Lazily invokes an action for each value in the sequence, and executes an action for successful termination.                                                                                             
![Public method]![Static member] | [Do&lt;TSource>(IEnumerable&lt;TSource>, Action&lt;TSource>, Action&lt;Exception>, Action)][48]                                                                                      |                                                                                                                                                                                                         
![Public method]![Static member] | [Do&lt;TSource>(IQueryable&lt;TSource>, Expression&lt;Action&lt;TSource>>, Expression&lt;Action&lt;Exception>>, Expression&lt;Action>)][49]                                          | Lazily invokes an action for each value in the sequence, and executes an action upon successful or exceptional termination.                                                                             
![Public method]![Static member] | [DoWhile&lt;TResult>(IEnumerable&lt;TResult>, Func&lt;Boolean>)][50]                                                                                                                 |                                                                                                                                                                                                         
![Public method]![Static member] | [DoWhile&lt;TResult>(IQueryable&lt;TResult>, Expression&lt;Func&lt;Boolean>>)][51]                                                                                                   | Generates an enumerable sequence by repeating a source sequence as long as the given loop postcondition holds.                                                                                          
![Public method]![Static member] | [Empty&lt;TResult>()][52]                                                                                                                                                            |                                                                                                                                                                                                         
![Public method]![Static member] | [Empty&lt;TResult>(IQueryProvider)][53]                                                                                                                                              | Returns a sequence with no elements.                                                                                                                                                                    
![Public method]![Static member] | [Expand&lt;TSource>(IEnumerable&lt;TSource>, Func&lt;TSource, IEnumerable&lt;TSource>>)][54]                                                                                         |                                                                                                                                                                                                         
![Public method]![Static member] | [Expand&lt;TSource>(IQueryable&lt;TSource>, Expression&lt;Func&lt;TSource, IEnumerable&lt;TSource>>>)][55]                                                                           | Expands the sequence by recursively applying a selector function.                                                                                                                                       
![Public method]![Static member] | [Finally&lt;TSource>(IEnumerable&lt;TSource>, Action)][56]                                                                                                                           |                                                                                                                                                                                                         
![Public method]![Static member] | [Finally&lt;TSource>(IQueryable&lt;TSource>, Expression&lt;Action>)][57]                                                                                                             | Creates a sequence whose termination or disposal of an enumerator causes a finally action to be executed.                                                                                               
![Public method]![Static member] | [For&lt;TSource, TResult>(IEnumerable&lt;TSource>, Func&lt;TSource, IEnumerable&lt;TResult>>)][58]                                                                                   |                                                                                                                                                                                                         
![Public method]![Static member] | [For&lt;TSource, TResult>(IQueryProvider, IEnumerable&lt;TSource>, Expression&lt;Func&lt;TSource, IEnumerable&lt;TResult>>>)][59]                                                    | Generates a sequence by enumerating a source sequence, mapping its elements on result sequences, and concatenating those sequences.                                                                     
![Public method]![Static member] | [Generate&lt;TState, TResult>(TState, Func&lt;TState, Boolean>, Func&lt;TState, TState>, Func&lt;TState, TResult>)][60]                                                              |                                                                                                                                                                                                         
![Public method]![Static member] | [Generate&lt;TState, TResult>(IQueryProvider, TState, Expression&lt;Func&lt;TState, Boolean>>, Expression&lt;Func&lt;TState, TState>>, Expression&lt;Func&lt;TState, TResult>>)][61] | Generates a sequence by mimicking a for loop.                                                                                                                                                           
![Public method]![Static member] | [Hide&lt;TSource>(IEnumerable&lt;TSource>)][62]                                                                                                                                      |                                                                                                                                                                                                         
![Public method]![Static member] | [Hide&lt;TSource>(IQueryable&lt;TSource>)][63]                                                                                                                                       | Hides the enumerable sequence object identity.                                                                                                                                                          
![Public method]![Static member] | [If&lt;TResult>(Func&lt;Boolean>, IEnumerable&lt;TResult>)][64]                                                                                                                      |                                                                                                                                                                                                         
![Public method]![Static member] | [If&lt;TResult>(Func&lt;Boolean>, IEnumerable&lt;TResult>, IEnumerable&lt;TResult>)][65]                                                                                             |                                                                                                                                                                                                         
![Public method]![Static member] | [If&lt;TResult>(IQueryProvider, Expression&lt;Func&lt;Boolean>>, IEnumerable&lt;TResult>)][66]                                                                                       | Returns an enumerable sequence if the evaluation result of the given condition is true, otherwise returns an empty sequence.                                                                            
![Public method]![Static member] | [If&lt;TResult>(IQueryProvider, Expression&lt;Func&lt;Boolean>>, IEnumerable&lt;TResult>, IEnumerable&lt;TResult>)][67]                                                              | Returns an enumerable sequence based on the evaluation result of the given condition.                                                                                                                   
![Public method]![Static member] | [IgnoreElements&lt;TSource>(IEnumerable&lt;TSource>)][68]                                                                                                                            |                                                                                                                                                                                                         
![Public method]![Static member] | [IgnoreElements&lt;TSource>(IQueryable&lt;TSource>)][69]                                                                                                                             | Ignores all elements in the source sequence.                                                                                                                                                            
![Public method]![Static member] | [IsEmpty&lt;TSource>(IEnumerable&lt;TSource>)][70]                                                                                                                                   |                                                                                                                                                                                                         
![Public method]![Static member] | [IsEmpty&lt;TSource>(IQueryable&lt;TSource>)][71]                                                                                                                                    | Determines whether an enumerable sequence is empty.                                                                                                                                                     
![Public method]![Static member] | [Max&lt;TSource>(IEnumerable&lt;TSource>, IComparer&lt;TSource>)][72]                                                                                                                |                                                                                                                                                                                                         
![Public method]![Static member] | [Max&lt;TSource>(IQueryable&lt;TSource>, IComparer&lt;TSource>)][73]                                                                                                                 | Returns the maximum value in the enumerable sequence by using the specified comparer to compare values.                                                                                                 
![Public method]![Static member] | [MaxBy&lt;TSource, TKey>(IEnumerable&lt;TSource>, Func&lt;TSource, TKey>)][74]                                                                                                       |                                                                                                                                                                                                         
![Public method]![Static member] | [MaxBy&lt;TSource, TKey>(IQueryable&lt;TSource>, Expression&lt;Func&lt;TSource, TKey>>)][75]                                                                                         | Returns the elements with the maximum key value by using the default comparer to compare key values.                                                                                                    
![Public method]![Static member] | [MaxBy&lt;TSource, TKey>(IEnumerable&lt;TSource>, Func&lt;TSource, TKey>, IComparer&lt;TKey>)][76]                                                                                   |                                                                                                                                                                                                         
![Public method]![Static member] | [MaxBy&lt;TSource, TKey>(IQueryable&lt;TSource>, Expression&lt;Func&lt;TSource, TKey>>, IComparer&lt;TKey>)][77]                                                                     | Returns the elements with the minimum key value by using the specified comparer to compare key values.                                                                                                  
![Public method]![Static member] | [Memoize&lt;TSource, TResult>(IEnumerable&lt;TSource>, Func&lt;IEnumerable&lt;TSource>, IEnumerable&lt;TResult>>)][78]                                                               |                                                                                                                                                                                                         
![Public method]![Static member] | [Memoize&lt;TSource, TResult>(IQueryable&lt;TSource>, Expression&lt;Func&lt;IEnumerable&lt;TSource>, IEnumerable&lt;TResult>>>)][79]                                                 | Memoizes the source sequence within a selector function where each enumerator can get access to all of the sequence's elements without causing multiple enumerations over the source.                   
![Public method]![Static member] | [Memoize&lt;TSource, TResult>(IEnumerable&lt;TSource>, Int32, Func&lt;IEnumerable&lt;TSource>, IEnumerable&lt;TResult>>)][80]                                                        |                                                                                                                                                                                                         
![Public method]![Static member] | [Memoize&lt;TSource, TResult>(IQueryable&lt;TSource>, Int32, Expression&lt;Func&lt;IEnumerable&lt;TSource>, IEnumerable&lt;TResult>>>)][81]                                          | Memoizes the source sequence within a selector function where a specified number of enumerators can get access to all of the sequence's elements without causing multiple enumerations over the source. 
![Public method]![Static member] | [Min&lt;TSource>(IEnumerable&lt;TSource>, IComparer&lt;TSource>)][82]                                                                                                                |                                                                                                                                                                                                         
![Public method]![Static member] | [Min&lt;TSource>(IQueryable&lt;TSource>, IComparer&lt;TSource>)][83]                                                                                                                 | Returns the minimum value in the enumerable sequence by using the specified comparer to compare values.                                                                                                 
![Public method]![Static member] | [MinBy&lt;TSource, TKey>(IEnumerable&lt;TSource>, Func&lt;TSource, TKey>)][84]                                                                                                       |                                                                                                                                                                                                         
![Public method]![Static member] | [MinBy&lt;TSource, TKey>(IQueryable&lt;TSource>, Expression&lt;Func&lt;TSource, TKey>>)][85]                                                                                         | Returns the elements with the minimum key value by using the default comparer to compare key values.                                                                                                    
![Public method]![Static member] | [MinBy&lt;TSource, TKey>(IEnumerable&lt;TSource>, Func&lt;TSource, TKey>, IComparer&lt;TKey>)][86]                                                                                   |                                                                                                                                                                                                         
![Public method]![Static member] | [MinBy&lt;TSource, TKey>(IQueryable&lt;TSource>, Expression&lt;Func&lt;TSource, TKey>>, IComparer&lt;TKey>)][87]                                                                     | Returns the elements with the minimum key value by using the specified comparer to compare key values.                                                                                                  
![Public method]![Static member] | [OnErrorResumeNext&lt;TSource>(IEnumerable&lt;IEnumerable&lt;TSource>>)][88]                                                                                                         |                                                                                                                                                                                                         
![Public method]![Static member] | [OnErrorResumeNext&lt;TSource>(IEnumerable&lt;TSource>[])][89]                                                                                                                       |                                                                                                                                                                                                         
![Public method]![Static member] | [OnErrorResumeNext&lt;TSource>(IQueryable&lt;IEnumerable&lt;TSource>>)][90]                                                                                                          | Creates a sequence that concatenates the given sequences, regardless of whether an error occurs in any of the sequences.                                                                                
![Public method]![Static member] | [OnErrorResumeNext&lt;TSource>(IEnumerable&lt;TSource>, IEnumerable&lt;TSource>)][91]                                                                                                |                                                                                                                                                                                                         
![Public method]![Static member] | [OnErrorResumeNext&lt;TSource>(IQueryable&lt;TSource>, IEnumerable&lt;TSource>)][92]                                                                                                 | Creates a sequence that concatenates both given sequences, regardless of whether an error occurs.                                                                                                       
![Public method]![Static member] | [OnErrorResumeNext&lt;TSource>(IQueryProvider, IEnumerable&lt;TSource>[])][93]                                                                                                       | Creates a sequence that concatenates the given sequences, regardless of whether an error occurs in any of the sequences.                                                                                
![Public method]![Static member] | [Publish&lt;TSource, TResult>(IEnumerable&lt;TSource>, Func&lt;IEnumerable&lt;TSource>, IEnumerable&lt;TResult>>)][94]                                                               |                                                                                                                                                                                                         
![Public method]![Static member] | [Publish&lt;TSource, TResult>(IQueryable&lt;TSource>, Expression&lt;Func&lt;IEnumerable&lt;TSource>, IEnumerable&lt;TResult>>>)][95]                                                 | Publishes the source sequence within a selector function where each enumerator can obtain a view over a tail of the source sequence.                                                                    
![Public method]![Static member] | [Range(Int32, Int32)][96]                                                                                                                                                            |                                                                                                                                                                                                         
![Public method]![Static member] | [Range(IQueryProvider, Int32, Int32)][97]                                                                                                                                            | Generates a sequence of integral numbers within a specified range.                                                                                                                                      
![Public method]![Static member] | [Repeat&lt;TSource>(IEnumerable&lt;TSource>)][98]                                                                                                                                    |                                                                                                                                                                                                         
![Public method]![Static member] | [Repeat&lt;TSource>(IQueryable&lt;TSource>)][99]                                                                                                                                     | Repeats and concatenates the source sequence infinitely.                                                                                                                                                
![Public method]![Static member] | [Repeat&lt;TResult>(TResult)][100]                                                                                                                                                   |                                                                                                                                                                                                         
![Public method]![Static member] | [Repeat&lt;TSource>(IEnumerable&lt;TSource>, Int32)][101]                                                                                                                            |                                                                                                                                                                                                         
![Public method]![Static member] | [Repeat&lt;TSource>(IQueryable&lt;TSource>, Int32)][102]                                                                                                                             | Repeats and concatenates the source sequence the given number of times.                                                                                                                                 
![Public method]![Static member] | [Repeat&lt;TResult>(IQueryProvider, TResult)][103]                                                                                                                                   | Generates a sequence by repeating the given value infinitely.                                                                                                                                           
![Public method]![Static member] | [Repeat&lt;TResult>(TResult, Int32)][104]                                                                                                                                            |                                                                                                                                                                                                         
![Public method]![Static member] | [Repeat&lt;TResult>(IQueryProvider, TResult, Int32)][105]                                                                                                                            | Generates a sequence that contains one repeated value.                                                                                                                                                  
![Public method]![Static member] | [Retry&lt;TSource>(IEnumerable&lt;TSource>)][106]                                                                                                                                    |                                                                                                                                                                                                         
![Public method]![Static member] | [Retry&lt;TSource>(IQueryable&lt;TSource>)][107]                                                                                                                                     | Creates a sequence that retries enumerating the source sequence as long as an error occurs.                                                                                                             
![Public method]![Static member] | [Retry&lt;TSource>(IEnumerable&lt;TSource>, Int32)][108]                                                                                                                             |                                                                                                                                                                                                         
![Public method]![Static member] | [Retry&lt;TSource>(IQueryable&lt;TSource>, Int32)][109]                                                                                                                              | Creates a sequence that retries enumerating the source sequence as long as an error occurs, with the specified maximum number of retries.                                                               
![Public method]![Static member] | [Return&lt;TResult>(TResult)][110]                                                                                                                                                   |                                                                                                                                                                                                         
![Public method]![Static member] | [Return&lt;TResult>(IQueryProvider, TResult)][111]                                                                                                                                   | Returns a sequence with a single element.                                                                                                                                                               
![Public method]![Static member] | [Scan&lt;TSource>(IEnumerable&lt;TSource>, Func&lt;TSource, TSource, TSource>)][112]                                                                                                 |                                                                                                                                                                                                         
![Public method]![Static member] | [Scan&lt;TSource>(IQueryable&lt;TSource>, Expression&lt;Func&lt;TSource, TSource, TSource>>)][113]                                                                                   | Generates a sequence of accumulated values by scanning the source sequence and applying an accumulator function.                                                                                        
![Public method]![Static member] | [Scan&lt;TSource, TAccumulate>(IEnumerable&lt;TSource>, TAccumulate, Func&lt;TAccumulate, TSource, TAccumulate>)][114]                                                               |                                                                                                                                                                                                         
![Public method]![Static member] | [Scan&lt;TSource, TAccumulate>(IQueryable&lt;TSource>, TAccumulate, Expression&lt;Func&lt;TAccumulate, TSource, TAccumulate>>)][115]                                                 | Generates a sequence of accumulated values by scanning the source sequence and applying an accumulator function.                                                                                        
![Public method]![Static member] | [SelectMany&lt;TSource, TOther>(IEnumerable&lt;TSource>, IEnumerable&lt;TOther>)][116]                                                                                               |                                                                                                                                                                                                         
![Public method]![Static member] | [SelectMany&lt;TSource, TOther>(IQueryable&lt;TSource>, IEnumerable&lt;TOther>)][117]                                                                                                | Projects each element of a sequence to an given sequence and flattens the resulting sequences into one sequence.                                                                                        
![Public method]![Static member] | [Share&lt;TSource, TResult>(IEnumerable&lt;TSource>, Func&lt;IEnumerable&lt;TSource>, IEnumerable&lt;TResult>>)][118]                                                                |                                                                                                                                                                                                         
![Public method]![Static member] | [Share&lt;TSource, TResult>(IQueryable&lt;TSource>, Expression&lt;Func&lt;IEnumerable&lt;TSource>, IEnumerable&lt;TResult>>>)][119]                                                  | Shares the source sequence within a selector function where each enumerator can fetch the next element from the source sequence.                                                                        
![Public method]![Static member] | [SkipLast&lt;TSource>(IEnumerable&lt;TSource>, Int32)][120]                                                                                                                          |                                                                                                                                                                                                         
![Public method]![Static member] | [SkipLast&lt;TSource>(IQueryable&lt;TSource>, Int32)][121]                                                                                                                           | Bypasses a specified number of contiguous elements from the end of the sequence and returns the remaining elements.                                                                                     
![Public method]![Static member] | [StartWith&lt;TSource>(IEnumerable&lt;TSource>, TSource[])][122]                                                                                                                     |                                                                                                                                                                                                         
![Public method]![Static member] | [StartWith&lt;TSource>(IQueryable&lt;TSource>, TSource[])][123]                                                                                                                      | Returns the source sequence prefixed with the specified value.                                                                                                                                          
![Public method]![Static member] | [TakeLast&lt;TSource>(IEnumerable&lt;TSource>, Int32)][124]                                                                                                                          |                                                                                                                                                                                                         
![Public method]![Static member] | [TakeLast&lt;TSource>(IQueryable&lt;TSource>, Int32)][125]                                                                                                                           | Returns a specified number of contiguous elements from the end of the sequence.                                                                                                                         
![Public method]![Static member] | [Throw&lt;TResult>(Exception)][126]                                                                                                                                                  |                                                                                                                                                                                                         
![Public method]![Static member] | [Throw&lt;TResult>(IQueryProvider, Exception)][127]                                                                                                                                  | Returns a sequence that throws an exception upon enumeration.                                                                                                                                           
![Public method]![Static member] | [Using&lt;TSource, TResource>(Func&lt;TResource>, Func&lt;TResource, IEnumerable&lt;TSource>>)][128]                                                                                 |                                                                                                                                                                                                         
![Public method]![Static member] | [Using&lt;TSource, TResource>(IQueryProvider, Expression&lt;Func&lt;TResource>>, Expression&lt;Func&lt;TResource, IEnumerable&lt;TSource>>>)][129]                                   | Generates a sequence that's dependent on a resource object whose lifetime is determined by the sequence usage duration.                                                                                 
![Public method]![Static member] | [While&lt;TResult>(Func&lt;Boolean>, IEnumerable&lt;TResult>)][130]                                                                                                                  |                                                                                                                                                                                                         
![Public method]![Static member] | [While&lt;TResult>(IQueryProvider, Expression&lt;Func&lt;Boolean>>, IEnumerable&lt;TResult>)][131]                                                                                   | Generates an enumerable sequence by repeating a source sequence as long as the given loop condition holds.                                                                                              


See Also
--------

#### Reference
[System.Linq Namespace][2]  

[1]: http://msdn.microsoft.com/en-us/library/e5kfa45b
[2]: ../README.md
[3]: Provider.md
[4]: Buffer__1.md
[5]: Buffer__1_2.md
[6]: Buffer__1_1.md
[7]: Buffer__1_3.md
[8]: Case__2.md
[9]: Case__2_1.md
[10]: Case__2_2.md
[11]: Case__2_3.md
[12]: Catch__1.md
[13]: Catch__1_2.md
[14]: Catch__1_3.md
[15]: Catch__1_1.md
[16]: Catch__1_4.md
[17]: Catch__1_5.md
[18]: Catch__2.md
[19]: Catch__2_1.md
[20]: Concat__1.md
[21]: Concat__1_1.md
[22]: Concat__1_2.md
[23]: Concat__1_3.md
[24]: Create__1.md
[25]: Create__1_1.md
[26]: Defer__1.md
[27]: Defer__1_1.md
[28]: Distinct__2.md
[29]: Distinct__2_2.md
[30]: Distinct__2_1.md
[31]: Distinct__2_3.md
[32]: DistinctUntilChanged__1.md
[33]: DistinctUntilChanged__1_2.md
[34]: DistinctUntilChanged__1_1.md
[35]: DistinctUntilChanged__1_3.md
[36]: DistinctUntilChanged__2.md
[37]: DistinctUntilChanged__2_2.md
[38]: DistinctUntilChanged__2_1.md
[39]: DistinctUntilChanged__2_3.md
[40]: Do__1.md
[41]: Do__1_4.md
[42]: Do__1_5.md
[43]: Do__1_6.md
[44]: Do__1_1.md
[45]: Do__1_2.md
[46]: Do__1_7.md
[47]: Do__1_9.md
[48]: Do__1_3.md
[49]: Do__1_8.md
[50]: DoWhile__1.md
[51]: DoWhile__1_1.md
[52]: Empty__1.md
[53]: Empty__1_1.md
[54]: Expand__1.md
[55]: Expand__1_1.md
[56]: Finally__1.md
[57]: Finally__1_1.md
[58]: For__2.md
[59]: For__2_1.md
[60]: Generate__2_1.md
[61]: Generate__2.md
[62]: Hide__1.md
[63]: Hide__1_1.md
[64]: If__1.md
[65]: If__1_1.md
[66]: If__1_2.md
[67]: If__1_3.md
[68]: IgnoreElements__1.md
[69]: IgnoreElements__1_1.md
[70]: IsEmpty__1.md
[71]: IsEmpty__1_1.md
[72]: Max__1.md
[73]: Max__1_1.md
[74]: MaxBy__2.md
[75]: MaxBy__2_2.md
[76]: MaxBy__2_1.md
[77]: MaxBy__2_3.md
[78]: Memoize__2.md
[79]: Memoize__2_3.md
[80]: Memoize__2_1.md
[81]: Memoize__2_2.md
[82]: Min__1.md
[83]: Min__1_1.md
[84]: MinBy__2.md
[85]: MinBy__2_2.md
[86]: MinBy__2_1.md
[87]: MinBy__2_3.md
[88]: OnErrorResumeNext__1.md
[89]: OnErrorResumeNext__1_2.md
[90]: OnErrorResumeNext__1_3.md
[91]: OnErrorResumeNext__1_1.md
[92]: OnErrorResumeNext__1_4.md
[93]: OnErrorResumeNext__1_5.md
[94]: Publish__2.md
[95]: Publish__2_1.md
[96]: Range.md
[97]: Range_1.md
[98]: Repeat__1.md
[99]: Repeat__1_2.md
[100]: Repeat__1_6.md
[101]: Repeat__1_1.md
[102]: Repeat__1_3.md
[103]: Repeat__1_4.md
[104]: Repeat__1_7.md
[105]: Repeat__1_5.md
[106]: Retry__1.md
[107]: Retry__1_2.md
[108]: Retry__1_1.md
[109]: Retry__1_3.md
[110]: Return__1_1.md
[111]: Return__1.md
[112]: Scan__1.md
[113]: Scan__1_1.md
[114]: Scan__2.md
[115]: Scan__2_1.md
[116]: SelectMany__2.md
[117]: SelectMany__2_1.md
[118]: Share__2.md
[119]: Share__2_1.md
[120]: SkipLast__1.md
[121]: SkipLast__1_1.md
[122]: StartWith__1.md
[123]: StartWith__1_1.md
[124]: TakeLast__1.md
[125]: TakeLast__1_1.md
[126]: Throw__1.md
[127]: Throw__1_1.md
[128]: Using__2.md
[129]: Using__2_1.md
[130]: While__1.md
[131]: While__1_1.md
[Public property]: ../../_icons/pubproperty.gif "Public property"
[Static member]: ../../_icons/static.gif "Static member"
[Public method]: ../../_icons/pubmethod.gif "Public method"