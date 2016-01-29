# IBuffer(*T*) Interface
 

Represents a buffer exposing a shared view over an underlying enumerable sequence.

**Namespace:**&nbsp;<a href="N_System_Linq">System.Linq</a><br />**Assembly:**&nbsp;System.Interactive (in System.Interactive.dll) Version: 1.2.0.0

## Syntax

**C#**<br />
``` C#
public interface IBuffer<out T> : IEnumerable<T>, 
	IEnumerable, IDisposable

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Element type.</dd></dl>&nbsp;
The IBuffer(T) type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/s793z9y2" target="_blank">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*).)</td></tr></table>&nbsp;
<a href="#ibuffer(*t*)-interface">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_Buffer__1">Buffer(T)(Int32)</a></td><td>Overloaded.  
Generates a sequence of non-overlapping adjacent buffers over the source sequence.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_Buffer__1_1">Buffer(T)(Int32, Int32)</a></td><td>Overloaded.  
Generates a sequence of buffers over the source sequence, with specified length and possible overlap.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_Catch__1_1">Catch(T)(IEnumerable(T))</a></td><td>Overloaded.  
Creates a sequence that returns the elements of the first sequence, switching to the second in case of an error.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_Catch__2">Catch(T, TException)(Func(TException, IEnumerable(T)))</a></td><td>Overloaded.  
Creates a sequence that corresponds to the source sequence, concatenating it with the sequence resulting from calling an exception handler function in case of an error.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_Distinct__2">Distinct(T, TKey)(Func(T, TKey))</a></td><td>Overloaded.  
Returns elements with a distinct key value by using the default equality comparer to compare key values.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_Distinct__2_1">Distinct(T, TKey)(Func(T, TKey), IEqualityComparer(TKey))</a></td><td>Overloaded.  
Returns elements with a distinct key value by using the specified equality comparer to compare key values.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_DistinctUntilChanged__1">DistinctUntilChanged(T)()</a></td><td>Overloaded.  
Returns consecutive distinct elements by using the default equality comparer to compare values.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_DistinctUntilChanged__1_1">DistinctUntilChanged(T)(IEqualityComparer(T))</a></td><td>Overloaded.  
Returns consecutive distinct elements by using the specified equality comparer to compare values.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_DistinctUntilChanged__2">DistinctUntilChanged(T, TKey)(Func(T, TKey))</a></td><td>Overloaded.  
Returns consecutive distinct elements based on a key value by using the specified equality comparer to compare key values.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_DistinctUntilChanged__2_1">DistinctUntilChanged(T, TKey)(Func(T, TKey), IEqualityComparer(TKey))</a></td><td>Overloaded.  
Returns consecutive distinct elements based on a key value by using the specified equality comparer to compare key values.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_Do__1">Do(T)(Action(T))</a></td><td>Overloaded.  
Lazily invokes an action for each value in the sequence.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_Do__1_4">Do(T)(IObserver(T))</a></td><td>Overloaded.  
Lazily invokes observer methods for each value in the sequence, and upon successful or exceptional termination.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_Do__1_1">Do(T)(Action(T), Action)</a></td><td>Overloaded.  
Lazily invokes an action for each value in the sequence, and executes an action for successful termination.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_Do__1_2">Do(T)(Action(T), Action(Exception))</a></td><td>Overloaded.  
Lazily invokes an action for each value in the sequence, and executes an action upon exceptional termination.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_Do__1_3">Do(T)(Action(T), Action(Exception), Action)</a></td><td>Overloaded.  
Lazily invokes an action for each value in the sequence, and executes an action upon successful or exceptional termination.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_DoWhile__1">DoWhile(T)</a></td><td>
Generates an enumerable sequence by repeating a source sequence as long as the given loop postcondition holds.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_Expand__1">Expand(T)</a></td><td>
Expands the sequence by recursively applying a selector function.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_Finally__1">Finally(T)</a></td><td>
Creates a sequence whose termination or disposal of an enumerator causes a finally action to be executed.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_ForEach__1">ForEach(T)(Action(T))</a></td><td>Overloaded.  
Enumerates the sequence and invokes the given action for each value in the sequence.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_ForEach__1_1">ForEach(T)(Action(T, Int32))</a></td><td>Overloaded.  
Enumerates the sequence and invokes the given action for each value in the sequence.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_Hide__1">Hide(T)</a></td><td>
Hides the enumerable sequence object identity.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_IgnoreElements__1">IgnoreElements(T)</a></td><td>
Ignores all elements in the source sequence.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_IsEmpty__1">IsEmpty(T)</a></td><td>
Determines whether an enumerable sequence is empty.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_Max__1">Max(T)</a></td><td>
Returns the maximum value in the enumerable sequence by using the specified comparer to compare values.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_MaxBy__2">MaxBy(T, TKey)(Func(T, TKey))</a></td><td>Overloaded.  
Returns the elements with the maximum key value by using the default comparer to compare key values.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_MaxBy__2_1">MaxBy(T, TKey)(Func(T, TKey), IComparer(TKey))</a></td><td>Overloaded.  
Returns the elements with the minimum key value by using the specified comparer to compare key values.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_System_Linq_EnumerableEx_Memoize__1">Memoize(T)()</a></td><td>Overloaded.  
Creates a buffer with a view over the source sequence, causing each enumerator to obtain access to all of the sequence's elements without causing multiple enumerations over the source.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_Memoize__1_1">Memoize(T)(Int32)</a></td><td>Overloaded.  
Creates a buffer with a view over the source sequence, causing a specified number of enumerators to obtain access to all of the sequence's elements without causing multiple enumerations over the source.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_Memoize__2">Memoize(T, TResult)(Func(IEnumerable(T), IEnumerable(TResult)))</a></td><td>Overloaded.  
Memoizes the source sequence within a selector function where each enumerator can get access to all of the sequence's elements without causing multiple enumerations over the source.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_Memoize__2_1">Memoize(T, TResult)(Int32, Func(IEnumerable(T), IEnumerable(TResult)))</a></td><td>Overloaded.  
Memoizes the source sequence within a selector function where a specified number of enumerators can get access to all of the sequence's elements without causing multiple enumerations over the source.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_Min__1">Min(T)</a></td><td>
Returns the minimum value in the enumerable sequence by using the specified comparer to compare values.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_MinBy__2">MinBy(T, TKey)(Func(T, TKey))</a></td><td>Overloaded.  
Returns the elements with the minimum key value by using the default comparer to compare key values.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_MinBy__2_1">MinBy(T, TKey)(Func(T, TKey), IComparer(TKey))</a></td><td>Overloaded.  
Returns the elements with the minimum key value by using the specified comparer to compare key values.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_OnErrorResumeNext__1_1">OnErrorResumeNext(T)</a></td><td>
Creates a sequence that concatenates both given sequences, regardless of whether an error occurs.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_System_Linq_EnumerableEx_Publish__1">Publish(T)()</a></td><td>Overloaded.  
Creates a buffer with a view over the source sequence, causing each enumerator to obtain access to the remainder of the sequence from the current index in the buffer.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_Publish__2">Publish(T, TResult)(Func(IEnumerable(T), IEnumerable(TResult)))</a></td><td>Overloaded.  
Publishes the source sequence within a selector function where each enumerator can obtain a view over a tail of the source sequence.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_Repeat__1">Repeat(T)()</a></td><td>Overloaded.  
Repeats and concatenates the source sequence infinitely.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_Repeat__1_1">Repeat(T)(Int32)</a></td><td>Overloaded.  
Repeats and concatenates the source sequence the given number of times.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_Retry__1">Retry(T)()</a></td><td>Overloaded.  
Creates a sequence that retries enumerating the source sequence as long as an error occurs.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_Retry__1_1">Retry(T)(Int32)</a></td><td>Overloaded.  
Creates a sequence that retries enumerating the source sequence as long as an error occurs, with the specified maximum number of retries.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_Scan__1">Scan(T)(Func(T, T, T))</a></td><td>Overloaded.  
Generates a sequence of accumulated values by scanning the source sequence and applying an accumulator function.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_Scan__2">Scan(T, TAccumulate)(TAccumulate, Func(TAccumulate, T, TAccumulate))</a></td><td>Overloaded.  
Generates a sequence of accumulated values by scanning the source sequence and applying an accumulator function.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_SelectMany__2">SelectMany(T, TOther)</a></td><td>
Projects each element of a sequence to an given sequence and flattens the resulting sequences into one sequence.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_System_Linq_EnumerableEx_Share__1">Share(T)()</a></td><td>Overloaded.  
Creates a buffer with a shared view over the source sequence, causing each enumerator to fetch the next element from the source sequence.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_Share__2">Share(T, TResult)(Func(IEnumerable(T), IEnumerable(TResult)))</a></td><td>Overloaded.  
Shares the source sequence within a selector function where each enumerator can fetch the next element from the source sequence.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_SkipLast__1">SkipLast(T)</a></td><td>
Bypasses a specified number of contiguous elements from the end of the sequence and returns the remaining elements.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_StartWith__1">StartWith(T)</a></td><td>
Returns the source sequence prefixed with the specified value.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_EnumerableEx_TakeLast__1">TakeLast(T)</a></td><td>
Returns a specified number of contiguous elements from the end of the sequence.
 (Defined by <a href="T_System_Linq_EnumerableEx">EnumerableEx</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_System_Linq_AsyncEnumerable_ToAsyncEnumerable__1">ToAsyncEnumerable(T)</a></td><td> (Defined by <a href="T_System_Linq_AsyncEnumerable">AsyncEnumerable</a>.)</td></tr></table>&nbsp;
<a href="#ibuffer(*t*)-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_System_Linq">System.Linq Namespace</a><br />