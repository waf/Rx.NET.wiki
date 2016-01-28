
# System.Interactive


## T:System.Linq.EnumerableEx

Provides a set of additional static methods that allow querying enumerable sequences.


### M:System.Linq.EnumerableEx.Buffer``1(source, count)

Generates a sequence of non-overlapping adjacent buffers over the source sequence.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| count | *System.Int32*<br>Number of elements for allocated buffers. |


#### Returns

Sequence of buffers containing source sequence elements.


### M:System.Linq.EnumerableEx.Buffer``1(source, count, skip)

Generates a sequence of buffers over the source sequence, with specified length and possible overlap.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| count | *System.Int32*<br>Number of elements for allocated buffers. |
| skip | *System.Int32*<br>Number of elements to skip between the start of consecutive buffers. |


#### Returns

Sequence of buffers containing source sequence elements.


### M:System.Linq.EnumerableEx.Case``2(System.Func{``0},System.Collections.Generic.IDictionary{``0,System.Collections.Generic.IEnumerable{``1}})

Returns a sequence from a dictionary based on the result of evaluating a selector function.

| Name | Description |
| ---- | ----------- |
| selector | *Unknown type*<br>Selector function used to pick a sequence from the given sources. |
| sources | *Unknown type*<br>Dictionary mapping selector values onto resulting sequences. |


#### Returns

The source sequence corresponding with the evaluated selector value; otherwise, an empty sequence.


### M:System.Linq.EnumerableEx.Case``2(System.Func{``0},System.Collections.Generic.IDictionary{``0,System.Collections.Generic.IEnumerable{``1}},System.Collections.Generic.IEnumerable{``1})

Returns a sequence from a dictionary based on the result of evaluating a selector function, also specifying a default sequence.

| Name | Description |
| ---- | ----------- |
| selector | *Unknown type*<br>Selector function used to pick a sequence from the given sources. |
| sources | *Unknown type*<br>Dictionary mapping selector values onto resulting sequences. |
| defaultSource | *Unknown type*<br>Default sequence to return in case there's no corresponding source for the computed selector value. |


#### Returns

The source sequence corresponding with the evaluated selector value; otherwise, the default source.


### M:System.Linq.EnumerableEx.Catch``1(first, second)

Creates a sequence that returns the elements of the first sequence, switching to the second in case of an error.

| Name | Description |
| ---- | ----------- |
| first | *System.Collections.Generic.IEnumerable{``0}*<br>First sequence. |
| second | *System.Collections.Generic.IEnumerable{``0}*<br>Second sequence, concatenated to the result in case the first sequence completes exceptionally. |


#### Returns

The first sequence, followed by the second sequence in case an error is produced.


### M:System.Linq.EnumerableEx.Catch``1(sources)

Creates a sequence by concatenating source sequences until a source sequence completes successfully.

| Name | Description |
| ---- | ----------- |
| sources | *System.Collections.Generic.IEnumerable{``0}[]*<br>Source sequences. |


#### Returns

Sequence that continues to concatenate source sequences while errors occur.


### M:System.Linq.EnumerableEx.Catch``1(sources)

Creates a sequence by concatenating source sequences until a source sequence completes successfully.

| Name | Description |
| ---- | ----------- |
| sources | *System.Collections.Generic.IEnumerable{System.Collections.Generic.IEnumerable{``0}}*<br>Source sequences. |


#### Returns

Sequence that continues to concatenate source sequences while errors occur.


### M:System.Linq.EnumerableEx.Catch``2(System.Collections.Generic.IEnumerable{``0},System.Func{``1,System.Collections.Generic.IEnumerable{``0}})

Creates a sequence that corresponds to the source sequence, concatenating it with the sequence resulting from calling an exception handler function in case of an error.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| handler | *Unknown type*<br>Handler to invoke when an exception of the specified type occurs. |


#### Returns

Source sequence, concatenated with an exception handler result sequence in case of an error.


### M:System.Linq.EnumerableEx.Concat``1(sources)

Concatenates the input sequences.

| Name | Description |
| ---- | ----------- |
| sources | *System.Collections.Generic.IEnumerable{``0}[]*<br>Source sequences. |


#### Returns

Sequence with the elements of the source sequences concatenated.


### M:System.Linq.EnumerableEx.Concat``1(sources)

Concatenates the input sequences.

| Name | Description |
| ---- | ----------- |
| sources | *System.Collections.Generic.IEnumerable{System.Collections.Generic.IEnumerable{``0}}*<br>Source sequences. |


#### Returns

Sequence with the elements of the source sequences concatenated.


### M:System.Linq.EnumerableEx.Create``1(create)

Creates an enumerable sequence based on an asynchronous method that provides a yielder.

| Name | Description |
| ---- | ----------- |
| create | *System.Action{System.Linq.IYielder{``0}}*<br>Delegate implementing an asynchronous method that can use the specified yielder to yield return values. |


#### Returns

Sequence that will use the asynchronous method to obtain its elements.


### M:System.Linq.EnumerableEx.Create``1(getEnumerator)

Creates an enumerable sequence based on an enumerator factory function.

| Name | Description |
| ---- | ----------- |
| getEnumerator | *System.Func{System.Collections.Generic.IEnumerator{``0}}*<br>Enumerator factory function. |


#### Returns

Sequence that will invoke the enumerator factory upon a call to GetEnumerator.


### M:System.Linq.EnumerableEx.Defer``1(enumerableFactory)

Creates an enumerable sequence based on an enumerable factory function.

| Name | Description |
| ---- | ----------- |
| enumerableFactory | *System.Func{System.Collections.Generic.IEnumerable{``0}}*<br>Enumerable factory function. |


#### Returns

Sequence that will invoke the enumerable factory upon a call to GetEnumerator.


### M:System.Linq.EnumerableEx.Distinct``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1})

Returns elements with a distinct key value by using the default equality comparer to compare key values.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| keySelector | *Unknown type*<br>Key selector. |


#### Returns

Sequence that contains the elements from the source sequence with distinct key values.


### M:System.Linq.EnumerableEx.Distinct``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1},System.Collections.Generic.IEqualityComparer{``1})

Returns elements with a distinct key value by using the specified equality comparer to compare key values.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| keySelector | *Unknown type*<br>Key selector. |
| comparer | *Unknown type*<br>Comparer used to compare key values. |


#### Returns

Sequence that contains the elements from the source sequence with distinct key values.


### M:System.Linq.EnumerableEx.DistinctUntilChanged``1(source)

Returns consecutive distinct elements by using the default equality comparer to compare values.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |


#### Returns

Sequence without adjacent non-distinct elements.


### M:System.Linq.EnumerableEx.DistinctUntilChanged``1(source, comparer)

Returns consecutive distinct elements by using the specified equality comparer to compare values.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| comparer | *System.Collections.Generic.IEqualityComparer{``0}*<br>Comparer used to compare values. |


#### Returns

Sequence without adjacent non-distinct elements.


### M:System.Linq.EnumerableEx.DistinctUntilChanged``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1})

Returns consecutive distinct elements based on a key value by using the specified equality comparer to compare key values.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| keySelector | *Unknown type*<br>Key selector. |


#### Returns

Sequence without adjacent non-distinct elements.


### M:System.Linq.EnumerableEx.DistinctUntilChanged``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1},System.Collections.Generic.IEqualityComparer{``1})

Returns consecutive distinct elements based on a key value by using the specified equality comparer to compare key values.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| keySelector | *Unknown type*<br>Key selector. |
| comparer | *System.Collections.Generic.IEqualityComparer{``0}*<br>Comparer used to compare key values. |


#### Returns

Sequence without adjacent non-distinct elements.


### M:System.Linq.EnumerableEx.Do``1(source, onNext)

Lazily invokes an action for each value in the sequence.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| onNext | *System.Action{``0}*<br>Action to invoke for each element. |


#### Returns

Sequence exhibiting the specified side-effects upon enumeration.


### M:System.Linq.EnumerableEx.Do``1(source, onNext, onCompleted)

Lazily invokes an action for each value in the sequence, and executes an action for successful termination.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| onNext | *System.Action{``0}*<br>Action to invoke for each element. |
| onCompleted | *System.Action*<br>Action to invoke on successful termination of the sequence. |


#### Returns

Sequence exhibiting the specified side-effects upon enumeration.


### M:System.Linq.EnumerableEx.Do``1(source, onNext, onError)

Lazily invokes an action for each value in the sequence, and executes an action upon exceptional termination.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| onNext | *System.Action{``0}*<br>Action to invoke for each element. |
| onError | *System.Action{System.Exception}*<br>Action to invoke on exceptional termination of the sequence. |


#### Returns

Sequence exhibiting the specified side-effects upon enumeration.


### M:System.Linq.EnumerableEx.Do``1(source, onNext, onError, onCompleted)

Lazily invokes an action for each value in the sequence, and executes an action upon successful or exceptional termination.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| onNext | *System.Action{``0}*<br>Action to invoke for each element. |
| onError | *System.Action{System.Exception}*<br>Action to invoke on exceptional termination of the sequence. |
| onCompleted | *System.Action*<br>Action to invoke on successful termination of the sequence. |


#### Returns

Sequence exhibiting the specified side-effects upon enumeration.


### M:System.Linq.EnumerableEx.Do``1(source, observer)

Lazily invokes observer methods for each value in the sequence, and upon successful or exceptional termination.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| observer | *System.IObserver{``0}*<br>Observer to invoke notification calls on. |


#### Returns

Sequence exhibiting the side-effects of observer method invocation upon enumeration.


### M:System.Linq.EnumerableEx.DoWhile``1(source, condition)

Generates an enumerable sequence by repeating a source sequence as long as the given loop postcondition holds.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence to repeat while the condition evaluates true. |
| condition | *System.Func{System.Boolean}*<br>Loop condition. |


#### Returns

Sequence generated by repeating the given sequence until the condition evaluates to false.


### M:System.Linq.EnumerableEx.Expand``1(System.Collections.Generic.IEnumerable{``0},System.Func{``0,System.Collections.Generic.IEnumerable{``0}})

Expands the sequence by recursively applying a selector function.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| selector | *Unknown type*<br>Selector function to retrieve the next sequence to expand. |


#### Returns

Sequence with results from the recursive expansion of the source sequence.


### M:System.Linq.EnumerableEx.Finally``1(source, finallyAction)

Creates a sequence whose termination or disposal of an enumerator causes a finally action to be executed.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| finallyAction | *System.Action*<br>Action to run upon termination of the sequence, or when an enumerator is disposed. |


#### Returns

Source sequence with guarantees on the invocation of the finally action.


### M:System.Linq.EnumerableEx.For``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,System.Collections.Generic.IEnumerable{``1}})

Generates a sequence by enumerating a source sequence, mapping its elements on result sequences, and concatenating those sequences.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| resultSelector | *Unknown type*<br>Result selector to evaluate for each iteration over the source. |


#### Returns

Sequence concatenating the inner sequences that result from evaluating the result selector on elements from the source.


### M:System.Linq.EnumerableEx.ForEach``1(System.Collections.Generic.IEnumerable{``0},System.Action{``0,System.Int32})

Enumerates the sequence and invokes the given action for each value in the sequence.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| onNext | *System.Action{``0}*<br>Action to invoke for each element. |

### M:System.Linq.EnumerableEx.ForEach``1(source, onNext)

Enumerates the sequence and invokes the given action for each value in the sequence.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| onNext | *System.Action{``0}*<br>Action to invoke for each element. |

### M:System.Linq.EnumerableEx.Generate``2(``0,System.Func{``0,System.Boolean},System.Func{``0,``0},System.Func{``0,``1})

Generates a sequence by mimicking a for loop.

| Name | Description |
| ---- | ----------- |
| initialState | *Unknown type*<br>Initial state of the generator loop. |
| condition | *System.Func{System.Boolean}*<br>Loop condition. |
| iterate | *Unknown type*<br>State update function to run after every iteration of the generator loop. |
| resultSelector | *Unknown type*<br>Result selector to compute resulting sequence elements. |


#### Returns

Sequence obtained by running the generator loop, yielding computed elements.


### M:System.Linq.EnumerableEx.Hide``1(source)

Hides the enumerable sequence object identity.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |


#### Returns

Enumerable sequence with the same behavior as the original, but hiding the source object identity.


#### Remarks

AsEnumerable doesn't hide the object identity, and simply acts as a cast to the IEnumerable<TSource> interface.


### M:System.Linq.EnumerableEx.If``1(condition, thenSource)

Returns an enumerable sequence if the evaluation result of the given condition is true, otherwise returns an empty sequence.

| Name | Description |
| ---- | ----------- |
| condition | *System.Func{System.Boolean}*<br>Condition to evaluate. |
| thenSource | *System.Collections.Generic.IEnumerable{``0}*<br>Sequence to return in case the condition evaluates true. |


#### Returns

The given input sequence if the condition evaluates true; otherwise, an empty sequence.


### M:System.Linq.EnumerableEx.If``1(condition, thenSource, elseSource)

Returns an enumerable sequence based on the evaluation result of the given condition.

| Name | Description |
| ---- | ----------- |
| condition | *System.Func{System.Boolean}*<br>Condition to evaluate. |
| thenSource | *System.Collections.Generic.IEnumerable{``0}*<br>Sequence to return in case the condition evaluates true. |
| elseSource | *System.Collections.Generic.IEnumerable{``0}*<br>Sequence to return in case the condition evaluates false. |


#### Returns

Either of the two input sequences based on the result of evaluating the condition.


### M:System.Linq.EnumerableEx.IgnoreElements``1(source)

Ignores all elements in the source sequence.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |


#### Returns

Source sequence without its elements.


### M:System.Linq.EnumerableEx.IsEmpty``1(source)

Determines whether an enumerable sequence is empty.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |


#### Returns

true if the sequence is empty; false otherwise.


### M:System.Linq.EnumerableEx.Max``1(source, comparer)

Returns the maximum value in the enumerable sequence by using the specified comparer to compare values.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| comparer | *System.Collections.Generic.IComparer{``0}*<br>Comparer used to determine the maximum value. |


#### Returns

Maximum value in the sequence.


### M:System.Linq.EnumerableEx.MaxBy``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1})

Returns the elements with the maximum key value by using the default comparer to compare key values.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| keySelector | *Unknown type*<br>Key selector used to extract the key for each element in the sequence. |


#### Returns

List with the elements that share the same maximum key value.


### M:System.Linq.EnumerableEx.MaxBy``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1},System.Collections.Generic.IComparer{``1})

Returns the elements with the minimum key value by using the specified comparer to compare key values.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| keySelector | *Unknown type*<br>Key selector used to extract the key for each element in the sequence. |
| comparer | *System.Collections.Generic.IComparer{``0}*<br>Comparer used to determine the maximum key value. |


#### Returns

List with the elements that share the same maximum key value.


### M:System.Linq.EnumerableEx.Memoize``1(source)

Creates a buffer with a view over the source sequence, causing each enumerator to obtain access to all of the sequence's elements without causing multiple enumerations over the source.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |


#### Returns

Buffer enabling each enumerator to retrieve all elements from the shared source sequence, without duplicating source enumeration side-effects.


### M:System.Linq.EnumerableEx.Memoize``1(source, readerCount)

Creates a buffer with a view over the source sequence, causing a specified number of enumerators to obtain access to all of the sequence's elements without causing multiple enumerations over the source.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| readerCount | *System.Int32*<br>Number of enumerators that can access the underlying buffer. Once every enumerator has obtained an element from the buffer, the element is removed from the buffer. |


#### Returns

Buffer enabling a specified number of enumerators to retrieve all elements from the shared source sequence, without duplicating source enumeration side-effects.


### M:System.Linq.EnumerableEx.Memoize``2(System.Collections.Generic.IEnumerable{``0},System.Func{System.Collections.Generic.IEnumerable{``0},System.Collections.Generic.IEnumerable{``1}})

Memoizes the source sequence within a selector function where each enumerator can get access to all of the sequence's elements without causing multiple enumerations over the source.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| selector | *Unknown type*<br>Selector function with memoized access to the source sequence for each enumerator. |


#### Returns

Sequence resulting from applying the selector function to the memoized view over the source sequence.


### M:System.Linq.EnumerableEx.Memoize``2(System.Collections.Generic.IEnumerable{``0},System.Int32,System.Func{System.Collections.Generic.IEnumerable{``0},System.Collections.Generic.IEnumerable{``1}})

Memoizes the source sequence within a selector function where a specified number of enumerators can get access to all of the sequence's elements without causing multiple enumerations over the source.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| readerCount | *System.Int32*<br>Number of enumerators that can access the underlying buffer. Once every enumerator has obtained an element from the buffer, the element is removed from the buffer. |
| selector | *Unknown type*<br>Selector function with memoized access to the source sequence for a specified number of enumerators. |


#### Returns

Sequence resulting from applying the selector function to the memoized view over the source sequence.


### M:System.Linq.EnumerableEx.Min``1(source, comparer)

Returns the minimum value in the enumerable sequence by using the specified comparer to compare values.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| comparer | *System.Collections.Generic.IComparer{``0}*<br>Comparer used to determine the minimum value. |


#### Returns

Minimum value in the sequence.


### M:System.Linq.EnumerableEx.MinBy``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1})

Returns the elements with the minimum key value by using the default comparer to compare key values.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| keySelector | *Unknown type*<br>Key selector used to extract the key for each element in the sequence. |


#### Returns

List with the elements that share the same minimum key value.


### M:System.Linq.EnumerableEx.MinBy``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1},System.Collections.Generic.IComparer{``1})

Returns the elements with the minimum key value by using the specified comparer to compare key values.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| keySelector | *Unknown type*<br>Key selector used to extract the key for each element in the sequence. |
| comparer | *System.Collections.Generic.IComparer{``0}*<br>Comparer used to determine the minimum key value. |


#### Returns

List with the elements that share the same minimum key value.


### M:System.Linq.EnumerableEx.OnErrorResumeNext``1(first, second)

Creates a sequence that concatenates both given sequences, regardless of whether an error occurs.

| Name | Description |
| ---- | ----------- |
| first | *System.Collections.Generic.IEnumerable{``0}*<br>First sequence. |
| second | *System.Collections.Generic.IEnumerable{``0}*<br>Second sequence. |


#### Returns

Sequence concatenating the elements of both sequences, ignoring errors.


### M:System.Linq.EnumerableEx.OnErrorResumeNext``1(sources)

Creates a sequence that concatenates the given sequences, regardless of whether an error occurs in any of the sequences.

| Name | Description |
| ---- | ----------- |
| sources | *System.Collections.Generic.IEnumerable{``0}[]*<br>Source sequences. |


#### Returns

Sequence concatenating the elements of the given sequences, ignoring errors.


### M:System.Linq.EnumerableEx.OnErrorResumeNext``1(sources)

Creates a sequence that concatenates the given sequences, regardless of whether an error occurs in any of the sequences.

| Name | Description |
| ---- | ----------- |
| sources | *System.Collections.Generic.IEnumerable{System.Collections.Generic.IEnumerable{``0}}*<br>Source sequences. |


#### Returns

Sequence concatenating the elements of the given sequences, ignoring errors.


### M:System.Linq.EnumerableEx.Publish``1(source)

Creates a buffer with a view over the source sequence, causing each enumerator to obtain access to the remainder of the sequence from the current index in the buffer.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |


#### Returns

Buffer enabling each enumerator to retrieve elements from the shared source sequence, starting from the index at the point of obtaining the enumerator.


### M:System.Linq.EnumerableEx.Publish``2(System.Collections.Generic.IEnumerable{``0},System.Func{System.Collections.Generic.IEnumerable{``0},System.Collections.Generic.IEnumerable{``1}})

Publishes the source sequence within a selector function where each enumerator can obtain a view over a tail of the source sequence.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| selector | *Unknown type*<br>Selector function with published access to the source sequence for each enumerator. |


#### Returns

Sequence resulting from applying the selector function to the published view over the source sequence.


### M:System.Linq.EnumerableEx.Repeat``1(value)

Generates a sequence by repeating the given value infinitely.

| Name | Description |
| ---- | ----------- |
| value | *``0*<br>Value to repreat in the resulting sequence. |


#### Returns

Sequence repeating the given value infinitely.


### M:System.Linq.EnumerableEx.Repeat``1(element, count)

Generates a sequence that contains one repeated value.

| Name | Description |
| ---- | ----------- |
| element | *``0*<br>The value to be repeated. |
| count | *System.Int32*<br>The number of times to repeat the value in the generated sequence. |


#### Returns

Sequence that contains a repeated value.


### M:System.Linq.EnumerableEx.Repeat``1(source)

Repeats and concatenates the source sequence infinitely.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |


#### Returns

Sequence obtained by concatenating the source sequence to itself infinitely.


### M:System.Linq.EnumerableEx.Repeat``1(source, count)

Repeats and concatenates the source sequence the given number of times.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| count | *System.Int32*<br>Number of times to repeat the source sequence. |


#### Returns

Sequence obtained by concatenating the source sequence to itself the specified number of times.


### M:System.Linq.EnumerableEx.Retry``1(source)

Creates a sequence that retries enumerating the source sequence as long as an error occurs.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |


#### Returns

Sequence concatenating the results of the source sequence as long as an error occurs.


### M:System.Linq.EnumerableEx.Retry``1(source, retryCount)

Creates a sequence that retries enumerating the source sequence as long as an error occurs, with the specified maximum number of retries.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| retryCount | *System.Int32*<br>Maximum number of retries. |


#### Returns

Sequence concatenating the results of the source sequence as long as an error occurs.


### M:System.Linq.EnumerableEx.Return``1(value)

Returns a sequence with a single element.

| Name | Description |
| ---- | ----------- |
| value | *``0*<br>Single element of the resulting sequence. |


#### Returns

Sequence with a single element.


### M:System.Linq.EnumerableEx.Scan``1(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``0,``0})

Generates a sequence of accumulated values by scanning the source sequence and applying an accumulator function.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| accumulator | *Unknown type*<br>Accumulation function to apply to the current accumulation value and each element of the sequence. |


#### Returns

Sequence with all intermediate accumulation values resulting from scanning the sequence.


### M:System.Linq.EnumerableEx.Scan``2(System.Collections.Generic.IEnumerable{``0},``1,System.Func{``1,``0,``1})

Generates a sequence of accumulated values by scanning the source sequence and applying an accumulator function.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| seed | *Unknown type*<br>Accumulator seed value. |
| accumulator | *Unknown type*<br>Accumulation function to apply to the current accumulation value and each element of the sequence. |


#### Returns

Sequence with all intermediate accumulation values resulting from scanning the sequence.


### M:System.Linq.EnumerableEx.SelectMany``2(source, other)

Projects each element of a sequence to an given sequence and flattens the resulting sequences into one sequence.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>A sequence of values to project. |
| other | *System.Collections.Generic.IEnumerable{``1}*<br>Inner sequence each source sequenec element is projected onto. |


#### Returns

Sequence flattening the sequences that result from projecting elements in the source sequence.


### M:System.Linq.EnumerableEx.Share``1(source)

Creates a buffer with a shared view over the source sequence, causing each enumerator to fetch the next element from the source sequence.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |


#### Returns

Buffer enabling each enumerator to retrieve elements from the shared source sequence.


### M:System.Linq.EnumerableEx.Share``2(System.Collections.Generic.IEnumerable{``0},System.Func{System.Collections.Generic.IEnumerable{``0},System.Collections.Generic.IEnumerable{``1}})

Shares the source sequence within a selector function where each enumerator can fetch the next element from the source sequence.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| selector | *Unknown type*<br>Selector function with shared access to the source sequence for each enumerator. |


#### Returns

Sequence resulting from applying the selector function to the shared view over the source sequence.


### M:System.Linq.EnumerableEx.SkipLast``1(source, count)

Bypasses a specified number of contiguous elements from the end of the sequence and returns the remaining elements.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| count | *System.Int32*<br>The number of elements to skip from the end of the sequence before returning the remaining elements. |


#### Returns

Sequence bypassing the specified number of elements counting from the end of the source sequence.


### M:System.Linq.EnumerableEx.StartWith``1(source, values)

Returns the source sequence prefixed with the specified value.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| values | *``0[]*<br>Values to prefix the sequence with. |


#### Returns

Sequence starting with the specified prefix value, followed by the source sequence.


### M:System.Linq.EnumerableEx.TakeLast``1(source, count)

Returns a specified number of contiguous elements from the end of the sequence.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Source sequence. |
| count | *System.Int32*<br>The number of elements to take from the end of the sequence. |


#### Returns

Sequence with the specified number of elements counting from the end of the source sequence.


### M:System.Linq.EnumerableEx.Throw``1(exception)

Returns a sequence that throws an exception upon enumeration.

| Name | Description |
| ---- | ----------- |
| exception | *System.Exception*<br>Exception to throw upon enumerating the resulting sequence. |


#### Returns

Sequence that throws the specified exception upon enumeration.


### M:System.Linq.EnumerableEx.Using``2(System.Func{``1},System.Func{``1,System.Collections.Generic.IEnumerable{``0}})

Generates a sequence that's dependent on a resource object whose lifetime is determined by the sequence usage duration.

| Name | Description |
| ---- | ----------- |
| resourceFactory | *Unknown type*<br>Resource factory function. |
| enumerableFactory | *System.Func{System.Collections.Generic.IEnumerable{``0}}*<br>Enumerable factory function, having access to the obtained resource. |


#### Returns

Sequence whose use controls the lifetime of the associated obtained resource.


### M:System.Linq.EnumerableEx.While``1(condition, source)

Generates an enumerable sequence by repeating a source sequence as long as the given loop condition holds.

| Name | Description |
| ---- | ----------- |
| condition | *System.Func{System.Boolean}*<br>Loop condition. |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Sequence to repeat while the condition evaluates true. |


#### Returns

Sequence generated by repeating the given sequence while the condition evaluates to true.


## T:System.Linq.IBuffer`1

Represents a buffer exposing a shared view over an underlying enumerable sequence.


## T:System.Linq.IYielder`1

Interface for yielding elements to enumerator.


### M:System.Linq.IYielder`1.Break

Stops the enumeration.


#### Returns

Awaitable object for use in an asynchronous method.


### M:System.Linq.IYielder`1.Return(value)

Yields a value to the enumerator.

| Name | Description |
| ---- | ----------- |
| value | *`0*<br>Value to yield return. |


#### Returns

Awaitable object for use in an asynchronous method.

