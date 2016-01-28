
# System.Interactive.Providers


## T:System.Linq.QueryableEx

Provides a set of additional static methods that allow querying enumerable sequences.


### M:System.Linq.QueryableEx.Buffer``1(source, count)

Generates a sequence of non-overlapping adjacent buffers over the source sequence.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| count | *System.Int32*<br>Number of elements for allocated buffers. |


#### Returns

Sequence of buffers containing source sequence elements.


### M:System.Linq.QueryableEx.Buffer``1(source, count, skip)

Generates a sequence of buffers over the source sequence, with specified length and possible overlap.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| count | *System.Int32*<br>Number of elements for allocated buffers. |
| skip | *System.Int32*<br>Number of elements to skip between the start of consecutive buffers. |


#### Returns

Sequence of buffers containing source sequence elements.


### M:System.Linq.QueryableEx.Case``2(System.Linq.IQueryProvider,System.Linq.Expressions.Expression{System.Func{``0}},System.Collections.Generic.IDictionary{``0,System.Collections.Generic.IEnumerable{``1}})

Returns a sequence from a dictionary based on the result of evaluating a selector function.

| Name | Description |
| ---- | ----------- |
| provider | *Unknown type*<br>Query provider. |
| selector | *Unknown type*<br>Selector function used to pick a sequence from the given sources. |
| sources | *System.Collections.Generic.IEnumerable{System.Collections.Generic.IEnumerable{``0}}*<br>Dictionary mapping selector values onto resulting sequences. |


#### Returns

The source sequence corresponding with the evaluated selector value; otherwise, an empty sequence.


### M:System.Linq.QueryableEx.Case``2(System.Linq.IQueryProvider,System.Linq.Expressions.Expression{System.Func{``0}},System.Collections.Generic.IDictionary{``0,System.Collections.Generic.IEnumerable{``1}},System.Collections.Generic.IEnumerable{``1})

Returns a sequence from a dictionary based on the result of evaluating a selector function, also specifying a default sequence.

| Name | Description |
| ---- | ----------- |
| provider | *Unknown type*<br>Query provider. |
| selector | *Unknown type*<br>Selector function used to pick a sequence from the given sources. |
| sources | *System.Collections.Generic.IEnumerable{System.Collections.Generic.IEnumerable{``0}}*<br>Dictionary mapping selector values onto resulting sequences. |
| defaultSource | *Unknown type*<br>Default sequence to return in case there's no corresponding source for the computed selector value. |


#### Returns

The source sequence corresponding with the evaluated selector value; otherwise, the default source.


### M:System.Linq.QueryableEx.Catch``1(first, second)

Creates a sequence that returns the elements of the first sequence, switching to the second in case of an error.

| Name | Description |
| ---- | ----------- |
| first | *System.Linq.IQueryable{``0}*<br>First sequence. |
| second | *System.Collections.Generic.IEnumerable{``0}*<br>Second sequence, concatenated to the result in case the first sequence completes exceptionally. |


#### Returns

The first sequence, followed by the second sequence in case an error is produced.


### M:System.Linq.QueryableEx.Catch``1(sources)

Creates a sequence by concatenating source sequences until a source sequence completes successfully.

| Name | Description |
| ---- | ----------- |
| sources | *System.Linq.IQueryable{System.Collections.Generic.IEnumerable{``0}}*<br>Source sequences. |


#### Returns

Sequence that continues to concatenate source sequences while errors occur.


### M:System.Linq.QueryableEx.Catch``1(provider, sources)

Creates a sequence by concatenating source sequences until a source sequence completes successfully.

| Name | Description |
| ---- | ----------- |
| provider | *System.Linq.IQueryProvider*<br>Query provider. |
| sources | *System.Collections.Generic.IEnumerable{``0}[]*<br>Source sequences. |


#### Returns

Sequence that continues to concatenate source sequences while errors occur.


### M:System.Linq.QueryableEx.Catch``2(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{``1,System.Collections.Generic.IEnumerable{``0}}})

Creates a sequence that corresponds to the source sequence, concatenating it with the sequence resulting from calling an exception handler function in case of an error.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| handler | *Unknown type*<br>Handler to invoke when an exception of the specified type occurs. |


#### Returns

Source sequence, concatenated with an exception handler result sequence in case of an error.


### M:System.Linq.QueryableEx.Concat``1(sources)

Concatenates the input sequences.

| Name | Description |
| ---- | ----------- |
| sources | *System.Linq.IQueryable{System.Collections.Generic.IEnumerable{``0}}*<br>Source sequences. |


#### Returns

Sequence with the elements of the source sequences concatenated.


### M:System.Linq.QueryableEx.Concat``1(provider, sources)

Concatenates the input sequences.

| Name | Description |
| ---- | ----------- |
| provider | *System.Linq.IQueryProvider*<br>Query provider. |
| sources | *System.Collections.Generic.IEnumerable{``0}[]*<br>Source sequences. |


#### Returns

Sequence with the elements of the source sequences concatenated.


### M:System.Linq.QueryableEx.Create``1(provider, getEnumerator)

Creates an enumerable sequence based on an enumerator factory function.

| Name | Description |
| ---- | ----------- |
| provider | *System.Linq.IQueryProvider*<br>Query provider. |
| getEnumerator | *System.Linq.Expressions.Expression{System.Func{System.Collections.Generic.IEnumerator{``0}}}*<br>Enumerator factory function. |


#### Returns

Sequence that will invoke the enumerator factory upon a call to GetEnumerator.


### M:System.Linq.QueryableEx.Defer``1(provider, enumerableFactory)

Creates an enumerable sequence based on an enumerable factory function.

| Name | Description |
| ---- | ----------- |
| provider | *System.Linq.IQueryProvider*<br>Query provider. |
| enumerableFactory | *System.Linq.Expressions.Expression{System.Func{System.Collections.Generic.IEnumerable{``0}}}*<br>Enumerable factory function. |


#### Returns

Sequence that will invoke the enumerable factory upon a call to GetEnumerator.


### M:System.Linq.QueryableEx.Distinct``2(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}})

Returns elements with a distinct key value by using the default equality comparer to compare key values.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| keySelector | *Unknown type*<br>Key selector. |


#### Returns

Sequence that contains the elements from the source sequence with distinct key values.


### M:System.Linq.QueryableEx.Distinct``2(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IEqualityComparer{``1})

Returns elements with a distinct key value by using the specified equality comparer to compare key values.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| keySelector | *Unknown type*<br>Key selector. |
| comparer | *System.Collections.Generic.IComparer{``0}*<br>Comparer used to compare key values. |


#### Returns

Sequence that contains the elements from the source sequence with distinct key values.


### M:System.Linq.QueryableEx.DistinctUntilChanged``1(source)

Returns consecutive distinct elements by using the default equality comparer to compare values.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |


#### Returns

Sequence without adjacent non-distinct elements.


### M:System.Linq.QueryableEx.DistinctUntilChanged``1(source, comparer)

Returns consecutive distinct elements by using the specified equality comparer to compare values.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| comparer | *System.Collections.Generic.IEqualityComparer{``0}*<br>Comparer used to compare values. |


#### Returns

Sequence without adjacent non-distinct elements.


### M:System.Linq.QueryableEx.DistinctUntilChanged``2(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}})

Returns consecutive distinct elements based on a key value by using the specified equality comparer to compare key values.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| keySelector | *Unknown type*<br>Key selector. |


#### Returns

Sequence without adjacent non-distinct elements.


### M:System.Linq.QueryableEx.DistinctUntilChanged``2(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IEqualityComparer{``1})

Returns consecutive distinct elements based on a key value by using the specified equality comparer to compare key values.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| keySelector | *Unknown type*<br>Key selector. |
| comparer | *System.Collections.Generic.IEqualityComparer{``0}*<br>Comparer used to compare key values. |


#### Returns

Sequence without adjacent non-distinct elements.


### M:System.Linq.QueryableEx.Do``1(source, observer)

Lazily invokes observer methods for each value in the sequence, and upon successful or exceptional termination.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| observer | *System.IObserver{``0}*<br>Observer to invoke notification calls on. |


#### Returns

Sequence exhibiting the side-effects of observer method invocation upon enumeration.


### M:System.Linq.QueryableEx.Do``1(source, onNext)

Lazily invokes an action for each value in the sequence.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| onNext | *System.Linq.Expressions.Expression{System.Action{``0}}*<br>Action to invoke for each element. |


#### Returns

Sequence exhibiting the specified side-effects upon enumeration.


### M:System.Linq.QueryableEx.Do``1(source, onNext, onError)

Lazily invokes an action for each value in the sequence, and executes an action upon exceptional termination.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| onNext | *System.Linq.Expressions.Expression{System.Action{``0}}*<br>Action to invoke for each element. |
| onError | *System.Linq.Expressions.Expression{System.Action{System.Exception}}*<br>Action to invoke on exceptional termination of the sequence. |


#### Returns

Sequence exhibiting the specified side-effects upon enumeration.


### M:System.Linq.QueryableEx.Do``1(source, onNext, onError, onCompleted)

Lazily invokes an action for each value in the sequence, and executes an action upon successful or exceptional termination.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| onNext | *System.Linq.Expressions.Expression{System.Action{``0}}*<br>Action to invoke for each element. |
| onError | *System.Linq.Expressions.Expression{System.Action{System.Exception}}*<br>Action to invoke on exceptional termination of the sequence. |
| onCompleted | *System.Linq.Expressions.Expression{System.Action}*<br>Action to invoke on successful termination of the sequence. |


#### Returns

Sequence exhibiting the specified side-effects upon enumeration.


### M:System.Linq.QueryableEx.Do``1(source, onNext, onCompleted)

Lazily invokes an action for each value in the sequence, and executes an action for successful termination.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| onNext | *System.Linq.Expressions.Expression{System.Action{``0}}*<br>Action to invoke for each element. |
| onCompleted | *System.Linq.Expressions.Expression{System.Action}*<br>Action to invoke on successful termination of the sequence. |


#### Returns

Sequence exhibiting the specified side-effects upon enumeration.


### M:System.Linq.QueryableEx.DoWhile``1(source, condition)

Generates an enumerable sequence by repeating a source sequence as long as the given loop postcondition holds.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence to repeat while the condition evaluates true. |
| condition | *System.Linq.Expressions.Expression{System.Func{System.Boolean}}*<br>Loop condition. |


#### Returns

Sequence generated by repeating the given sequence until the condition evaluates to false.


### M:System.Linq.QueryableEx.Empty``1(provider)

Returns a sequence with no elements.

| Name | Description |
| ---- | ----------- |
| provider | *System.Linq.IQueryProvider*<br>Query provider. |


#### Returns

Sequence with no elements.


### M:System.Linq.QueryableEx.Expand``1(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IEnumerable{``0}}})

Expands the sequence by recursively applying a selector function.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| selector | *Unknown type*<br>Selector function to retrieve the next sequence to expand. |


#### Returns

Sequence with results from the recursive expansion of the source sequence.


### M:System.Linq.QueryableEx.Finally``1(source, finallyAction)

Creates a sequence whose termination or disposal of an enumerator causes a finally action to be executed.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| finallyAction | *System.Linq.Expressions.Expression{System.Action}*<br>Action to run upon termination of the sequence, or when an enumerator is disposed. |


#### Returns

Source sequence with guarantees on the invocation of the finally action.


### M:System.Linq.QueryableEx.For``2(System.Linq.IQueryProvider,System.Collections.Generic.IEnumerable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IEnumerable{``1}}})

Generates a sequence by enumerating a source sequence, mapping its elements on result sequences, and concatenating those sequences.

| Name | Description |
| ---- | ----------- |
| provider | *System.Linq.IQueryProvider*<br>Query provider. |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| resultSelector | *Unknown type*<br>Result selector to evaluate for each iteration over the source. |


#### Returns

Sequence concatenating the inner sequences that result from evaluating the result selector on elements from the source.


### M:System.Linq.QueryableEx.Generate``2(System.Linq.IQueryProvider,``0,System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}},System.Linq.Expressions.Expression{System.Func{``0,``0}},System.Linq.Expressions.Expression{System.Func{``0,``1}})

Generates a sequence by mimicking a for loop.

| Name | Description |
| ---- | ----------- |
| provider | *System.Linq.IQueryProvider*<br>Query provider. |
| initialState | *Unknown type*<br>Initial state of the generator loop. |
| condition | *System.Linq.Expressions.Expression{System.Func{System.Boolean}}*<br>Loop condition. |
| iterate | *Unknown type*<br>State update function to run after every iteration of the generator loop. |
| resultSelector | *Unknown type*<br>Result selector to compute resulting sequence elements. |


#### Returns

Sequence obtained by running the generator loop, yielding computed elements.


### M:System.Linq.QueryableEx.Hide``1(source)

Hides the enumerable sequence object identity.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |


#### Returns

Enumerable sequence with the same behavior as the original, but hiding the source object identity.


#### Remarks

AsQueryable doesn't hide the object identity, and simply acts as a cast to the IQueryable<TSource> interface.


### M:System.Linq.QueryableEx.If``1(provider, condition, thenSource)

Returns an enumerable sequence if the evaluation result of the given condition is true, otherwise returns an empty sequence.

| Name | Description |
| ---- | ----------- |
| provider | *System.Linq.IQueryProvider*<br>Query provider. |
| condition | *System.Linq.Expressions.Expression{System.Func{System.Boolean}}*<br>Condition to evaluate. |
| thenSource | *System.Collections.Generic.IEnumerable{``0}*<br>Sequence to return in case the condition evaluates true. |


#### Returns

The given input sequence if the condition evaluates true; otherwise, an empty sequence.


### M:System.Linq.QueryableEx.If``1(provider, condition, thenSource, elseSource)

Returns an enumerable sequence based on the evaluation result of the given condition.

| Name | Description |
| ---- | ----------- |
| provider | *System.Linq.IQueryProvider*<br>Query provider. |
| condition | *System.Linq.Expressions.Expression{System.Func{System.Boolean}}*<br>Condition to evaluate. |
| thenSource | *System.Collections.Generic.IEnumerable{``0}*<br>Sequence to return in case the condition evaluates true. |
| elseSource | *System.Collections.Generic.IEnumerable{``0}*<br>Sequence to return in case the condition evaluates false. |


#### Returns

Either of the two input sequences based on the result of evaluating the condition.


### M:System.Linq.QueryableEx.IgnoreElements``1(source)

Ignores all elements in the source sequence.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |


#### Returns

Source sequence without its elements.


### M:System.Linq.QueryableEx.IsEmpty``1(source)

Determines whether an enumerable sequence is empty.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |


#### Returns

true if the sequence is empty; false otherwise.


### M:System.Linq.QueryableEx.Max``1(source, comparer)

Returns the maximum value in the enumerable sequence by using the specified comparer to compare values.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| comparer | *System.Collections.Generic.IComparer{``0}*<br>Comparer used to determine the maximum value. |


#### Returns

Maximum value in the sequence.


### M:System.Linq.QueryableEx.MaxBy``2(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}})

Returns the elements with the maximum key value by using the default comparer to compare key values.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| keySelector | *Unknown type*<br>Key selector used to extract the key for each element in the sequence. |


#### Returns

List with the elements that share the same maximum key value.


### M:System.Linq.QueryableEx.MaxBy``2(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IComparer{``1})

Returns the elements with the minimum key value by using the specified comparer to compare key values.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| keySelector | *Unknown type*<br>Key selector used to extract the key for each element in the sequence. |
| comparer | *System.Collections.Generic.IComparer{``0}*<br>Comparer used to determine the maximum key value. |


#### Returns

List with the elements that share the same maximum key value.


### M:System.Linq.QueryableEx.Memoize``2(System.Linq.IQueryable{``0},System.Int32,System.Linq.Expressions.Expression{System.Func{System.Collections.Generic.IEnumerable{``0},System.Collections.Generic.IEnumerable{``1}}})

Memoizes the source sequence within a selector function where a specified number of enumerators can get access to all of the sequence's elements without causing multiple enumerations over the source.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| readerCount | *System.Int32*<br>Number of enumerators that can access the underlying buffer. Once every enumerator has obtained an element from the buffer, the element is removed from the buffer. |
| selector | *Unknown type*<br>Selector function with memoized access to the source sequence for a specified number of enumerators. |


#### Returns

Sequence resulting from applying the selector function to the memoized view over the source sequence.


### M:System.Linq.QueryableEx.Memoize``2(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{System.Collections.Generic.IEnumerable{``0},System.Collections.Generic.IEnumerable{``1}}})

Memoizes the source sequence within a selector function where each enumerator can get access to all of the sequence's elements without causing multiple enumerations over the source.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| selector | *Unknown type*<br>Selector function with memoized access to the source sequence for each enumerator. |


#### Returns

Sequence resulting from applying the selector function to the memoized view over the source sequence.


### M:System.Linq.QueryableEx.Min``1(source, comparer)

Returns the minimum value in the enumerable sequence by using the specified comparer to compare values.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| comparer | *System.Collections.Generic.IComparer{``0}*<br>Comparer used to determine the minimum value. |


#### Returns

Minimum value in the sequence.


### M:System.Linq.QueryableEx.MinBy``2(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}})

Returns the elements with the minimum key value by using the default comparer to compare key values.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| keySelector | *Unknown type*<br>Key selector used to extract the key for each element in the sequence. |


#### Returns

List with the elements that share the same minimum key value.


### M:System.Linq.QueryableEx.MinBy``2(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IComparer{``1})

Returns the elements with the minimum key value by using the specified comparer to compare key values.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| keySelector | *Unknown type*<br>Key selector used to extract the key for each element in the sequence. |
| comparer | *System.Collections.Generic.IComparer{``0}*<br>Comparer used to determine the minimum key value. |


#### Returns

List with the elements that share the same minimum key value.


### M:System.Linq.QueryableEx.OnErrorResumeNext``1(first, second)

Creates a sequence that concatenates both given sequences, regardless of whether an error occurs.

| Name | Description |
| ---- | ----------- |
| first | *System.Linq.IQueryable{``0}*<br>First sequence. |
| second | *System.Collections.Generic.IEnumerable{``0}*<br>Second sequence. |


#### Returns

Sequence concatenating the elements of both sequences, ignoring errors.


### M:System.Linq.QueryableEx.OnErrorResumeNext``1(sources)

Creates a sequence that concatenates the given sequences, regardless of whether an error occurs in any of the sequences.

| Name | Description |
| ---- | ----------- |
| sources | *System.Linq.IQueryable{System.Collections.Generic.IEnumerable{``0}}*<br>Source sequences. |


#### Returns

Sequence concatenating the elements of the given sequences, ignoring errors.


### M:System.Linq.QueryableEx.OnErrorResumeNext``1(provider, sources)

Creates a sequence that concatenates the given sequences, regardless of whether an error occurs in any of the sequences.

| Name | Description |
| ---- | ----------- |
| provider | *System.Linq.IQueryProvider*<br>Query provider. |
| sources | *System.Collections.Generic.IEnumerable{``0}[]*<br>Source sequences. |


#### Returns

Sequence concatenating the elements of the given sequences, ignoring errors.


### P:System.Linq.QueryableEx.Provider

Gets the local Queryable provider.


### M:System.Linq.QueryableEx.Publish``2(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{System.Collections.Generic.IEnumerable{``0},System.Collections.Generic.IEnumerable{``1}}})

Publishes the source sequence within a selector function where each enumerator can obtain a view over a tail of the source sequence.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| selector | *Unknown type*<br>Selector function with published access to the source sequence for each enumerator. |


#### Returns

Sequence resulting from applying the selector function to the published view over the source sequence.


### M:System.Linq.QueryableEx.Range(provider, start, count)

Generates a sequence of integral numbers within a specified range.

| Name | Description |
| ---- | ----------- |
| provider | *System.Linq.IQueryProvider*<br>Query provider. |
| start | *System.Int32*<br>The value of the first integer in the sequence. |
| count | *System.Int32*<br>The number of sequential integers to generate. |


#### Returns

Sequence that contains a range of sequential integral numbers.


### M:System.Linq.QueryableEx.Repeat``1(source)

Repeats and concatenates the source sequence infinitely.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |


#### Returns

Sequence obtained by concatenating the source sequence to itself infinitely.


### M:System.Linq.QueryableEx.Repeat``1(source, count)

Repeats and concatenates the source sequence the given number of times.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| count | *System.Int32*<br>Number of times to repeat the source sequence. |


#### Returns

Sequence obtained by concatenating the source sequence to itself the specified number of times.


### M:System.Linq.QueryableEx.Repeat``1(provider, value)

Generates a sequence by repeating the given value infinitely.

| Name | Description |
| ---- | ----------- |
| provider | *System.Linq.IQueryProvider*<br>Query provider. |
| value | *``0*<br>Value to repreat in the resulting sequence. |


#### Returns

Sequence repeating the given value infinitely.


### M:System.Linq.QueryableEx.Repeat``1(provider, element, count)

Generates a sequence that contains one repeated value.

| Name | Description |
| ---- | ----------- |
| provider | *System.Linq.IQueryProvider*<br>Query provider. |
| element | *``0*<br>The value to be repeated. |
| count | *System.Int32*<br>The number of times to repeat the value in the generated sequence. |


#### Returns

Sequence that contains a repeated value.


### M:System.Linq.QueryableEx.Retry``1(source)

Creates a sequence that retries enumerating the source sequence as long as an error occurs.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |


#### Returns

Sequence concatenating the results of the source sequence as long as an error occurs.


### M:System.Linq.QueryableEx.Retry``1(source, retryCount)

Creates a sequence that retries enumerating the source sequence as long as an error occurs, with the specified maximum number of retries.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| retryCount | *System.Int32*<br>Maximum number of retries. |


#### Returns

Sequence concatenating the results of the source sequence as long as an error occurs.


### M:System.Linq.QueryableEx.Return``1(provider, value)

Returns a sequence with a single element.

| Name | Description |
| ---- | ----------- |
| provider | *System.Linq.IQueryProvider*<br>Query provider. |
| value | *``0*<br>Single element of the resulting sequence. |


#### Returns

Sequence with a single element.


### M:System.Linq.QueryableEx.Scan``1(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``0,``0}})

Generates a sequence of accumulated values by scanning the source sequence and applying an accumulator function.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| accumulator | *Unknown type*<br>Accumulation function to apply to the current accumulation value and each element of the sequence. |


#### Returns

Sequence with all intermediate accumulation values resulting from scanning the sequence.


### M:System.Linq.QueryableEx.Scan``2(System.Linq.IQueryable{``0},``1,System.Linq.Expressions.Expression{System.Func{``1,``0,``1}})

Generates a sequence of accumulated values by scanning the source sequence and applying an accumulator function.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| seed | *Unknown type*<br>Accumulator seed value. |
| accumulator | *Unknown type*<br>Accumulation function to apply to the current accumulation value and each element of the sequence. |


#### Returns

Sequence with all intermediate accumulation values resulting from scanning the sequence.


### M:System.Linq.QueryableEx.SelectMany``2(source, other)

Projects each element of a sequence to an given sequence and flattens the resulting sequences into one sequence.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>A sequence of values to project. |
| other | *System.Collections.Generic.IEnumerable{``1}*<br>Inner sequence each source sequenec element is projected onto. |


#### Returns

Sequence flattening the sequences that result from projecting elements in the source sequence.


### M:System.Linq.QueryableEx.Share``2(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{System.Collections.Generic.IEnumerable{``0},System.Collections.Generic.IEnumerable{``1}}})

Shares the source sequence within a selector function where each enumerator can fetch the next element from the source sequence.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| selector | *Unknown type*<br>Selector function with shared access to the source sequence for each enumerator. |


#### Returns

Sequence resulting from applying the selector function to the shared view over the source sequence.


### M:System.Linq.QueryableEx.SkipLast``1(source, count)

Bypasses a specified number of contiguous elements from the end of the sequence and returns the remaining elements.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| count | *System.Int32*<br>The number of elements to skip from the end of the sequence before returning the remaining elements. |


#### Returns

Sequence bypassing the specified number of elements counting from the end of the source sequence.


### M:System.Linq.QueryableEx.StartWith``1(source, values)

Returns the source sequence prefixed with the specified value.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| values | *``0[]*<br>Values to prefix the sequence with. |


#### Returns

Sequence starting with the specified prefix value, followed by the source sequence.


### M:System.Linq.QueryableEx.TakeLast``1(source, count)

Returns a specified number of contiguous elements from the end of the sequence.

| Name | Description |
| ---- | ----------- |
| source | *System.Linq.IQueryable{``0}*<br>Source sequence. |
| count | *System.Int32*<br>The number of elements to take from the end of the sequence. |


#### Returns

Sequence with the specified number of elements counting from the end of the source sequence.


### M:System.Linq.QueryableEx.Throw``1(provider, exception)

Returns a sequence that throws an exception upon enumeration.

| Name | Description |
| ---- | ----------- |
| provider | *System.Linq.IQueryProvider*<br>Query provider. |
| exception | *System.Exception*<br>Exception to throw upon enumerating the resulting sequence. |


#### Returns

Sequence that throws the specified exception upon enumeration.


### M:System.Linq.QueryableEx.Using``2(System.Linq.IQueryProvider,System.Linq.Expressions.Expression{System.Func{``1}},System.Linq.Expressions.Expression{System.Func{``1,System.Collections.Generic.IEnumerable{``0}}})

Generates a sequence that's dependent on a resource object whose lifetime is determined by the sequence usage duration.

| Name | Description |
| ---- | ----------- |
| provider | *System.Linq.IQueryProvider*<br>Query provider. |
| resourceFactory | *Unknown type*<br>Resource factory function. |
| enumerableFactory | *System.Linq.Expressions.Expression{System.Func{System.Collections.Generic.IEnumerable{``0}}}*<br>Enumerable factory function, having access to the obtained resource. |


#### Returns

Sequence whose use controls the lifetime of the associated obtained resource.


### M:System.Linq.QueryableEx.While``1(provider, condition, source)

Generates an enumerable sequence by repeating a source sequence as long as the given loop condition holds.

| Name | Description |
| ---- | ----------- |
| provider | *System.Linq.IQueryProvider*<br>Query provider. |
| condition | *System.Linq.Expressions.Expression{System.Func{System.Boolean}}*<br>Loop condition. |
| source | *System.Collections.Generic.IEnumerable{``0}*<br>Sequence to repeat while the condition evaluates true. |


#### Returns

Sequence generated by repeating the given sequence while the condition evaluates to true.

