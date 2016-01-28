#System.Interactive.Providers


##Linq.QueryableEx
            
Provides a set of additional static methods that allow querying enumerable sequences.
        
###Properties

####Provider
Gets the local Queryable provider.
###Methods


####IsEmpty``1(System.Linq.IQueryable{``0})
Determines whether an enumerable sequence is empty.
> #####Parameters
> **source:** Source sequence.

> #####Return value
> true if the sequence is empty; false otherwise.

####Min``1(System.Linq.IQueryable{``0},System.Collections.Generic.IComparer{``0})
Returns the minimum value in the enumerable sequence by using the specified comparer to compare values.
> #####Parameters
> **source:** Source sequence.

> **comparer:** Comparer used to determine the minimum value.

> #####Return value
> Minimum value in the sequence.

####MinBy``2(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}})
Returns the elements with the minimum key value by using the default comparer to compare key values.
> #####Parameters
> **source:** Source sequence.

> **keySelector:** Key selector used to extract the key for each element in the sequence.

> #####Return value
> List with the elements that share the same minimum key value.

####MinBy``2(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IComparer{``1})
Returns the elements with the minimum key value by using the specified comparer to compare key values.
> #####Parameters
> **source:** Source sequence.

> **keySelector:** Key selector used to extract the key for each element in the sequence.

> **comparer:** Comparer used to determine the minimum key value.

> #####Return value
> List with the elements that share the same minimum key value.

####Max``1(System.Linq.IQueryable{``0},System.Collections.Generic.IComparer{``0})
Returns the maximum value in the enumerable sequence by using the specified comparer to compare values.
> #####Parameters
> **source:** Source sequence.

> **comparer:** Comparer used to determine the maximum value.

> #####Return value
> Maximum value in the sequence.

####MaxBy``2(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}})
Returns the elements with the maximum key value by using the default comparer to compare key values.
> #####Parameters
> **source:** Source sequence.

> **keySelector:** Key selector used to extract the key for each element in the sequence.

> #####Return value
> List with the elements that share the same maximum key value.

####MaxBy``2(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IComparer{``1})
Returns the elements with the minimum key value by using the specified comparer to compare key values.
> #####Parameters
> **source:** Source sequence.

> **keySelector:** Key selector used to extract the key for each element in the sequence.

> **comparer:** Comparer used to determine the maximum key value.

> #####Return value
> List with the elements that share the same maximum key value.

####Share``2(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{System.Collections.Generic.IEnumerable{``0},System.Collections.Generic.IEnumerable{``1}}})
Shares the source sequence within a selector function where each enumerator can fetch the next element from the source sequence.
> #####Parameters
> **source:** Source sequence.

> **selector:** Selector function with shared access to the source sequence for each enumerator.

> #####Return value
> Sequence resulting from applying the selector function to the shared view over the source sequence.

####Publish``2(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{System.Collections.Generic.IEnumerable{``0},System.Collections.Generic.IEnumerable{``1}}})
Publishes the source sequence within a selector function where each enumerator can obtain a view over a tail of the source sequence.
> #####Parameters
> **source:** Source sequence.

> **selector:** Selector function with published access to the source sequence for each enumerator.

> #####Return value
> Sequence resulting from applying the selector function to the published view over the source sequence.

####Memoize``2(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{System.Collections.Generic.IEnumerable{``0},System.Collections.Generic.IEnumerable{``1}}})
Memoizes the source sequence within a selector function where each enumerator can get access to all of the sequence's elements without causing multiple enumerations over the source.
> #####Parameters
> **source:** Source sequence.

> **selector:** Selector function with memoized access to the source sequence for each enumerator.

> #####Return value
> Sequence resulting from applying the selector function to the memoized view over the source sequence.

####Memoize``2(System.Linq.IQueryable{``0},System.Int32,System.Linq.Expressions.Expression{System.Func{System.Collections.Generic.IEnumerable{``0},System.Collections.Generic.IEnumerable{``1}}})
Memoizes the source sequence within a selector function where a specified number of enumerators can get access to all of the sequence's elements without causing multiple enumerations over the source.
> #####Parameters
> **source:** Source sequence.

> **readerCount:** Number of enumerators that can access the underlying buffer. Once every enumerator has obtained an element from the buffer, the element is removed from the buffer.

> **selector:** Selector function with memoized access to the source sequence for a specified number of enumerators.

> #####Return value
> Sequence resulting from applying the selector function to the memoized view over the source sequence.

####Create``1(System.Linq.IQueryProvider,System.Linq.Expressions.Expression{System.Func{System.Collections.Generic.IEnumerator{``0}}})
Creates an enumerable sequence based on an enumerator factory function.
> #####Parameters
> **provider:** Query provider.

> **getEnumerator:** Enumerator factory function.

> #####Return value
> Sequence that will invoke the enumerator factory upon a call to GetEnumerator.

####Return``1(System.Linq.IQueryProvider,``0)
Returns a sequence with a single element.
> #####Parameters
> **provider:** Query provider.

> **value:** Single element of the resulting sequence.

> #####Return value
> Sequence with a single element.

####Throw``1(System.Linq.IQueryProvider,System.Exception)
Returns a sequence that throws an exception upon enumeration.
> #####Parameters
> **provider:** Query provider.

> **exception:** Exception to throw upon enumerating the resulting sequence.

> #####Return value
> Sequence that throws the specified exception upon enumeration.

####Defer``1(System.Linq.IQueryProvider,System.Linq.Expressions.Expression{System.Func{System.Collections.Generic.IEnumerable{``0}}})
Creates an enumerable sequence based on an enumerable factory function.
> #####Parameters
> **provider:** Query provider.

> **enumerableFactory:** Enumerable factory function.

> #####Return value
> Sequence that will invoke the enumerable factory upon a call to GetEnumerator.

####Generate``2(System.Linq.IQueryProvider,``0,System.Linq.Expressions.Expression{System.Func{``0,System.Boolean}},System.Linq.Expressions.Expression{System.Func{``0,``0}},System.Linq.Expressions.Expression{System.Func{``0,``1}})
Generates a sequence by mimicking a for loop.
> #####Parameters
> **provider:** Query provider.

> **initialState:** Initial state of the generator loop.

> **condition:** Loop condition.

> **iterate:** State update function to run after every iteration of the generator loop.

> **resultSelector:** Result selector to compute resulting sequence elements.

> #####Return value
> Sequence obtained by running the generator loop, yielding computed elements.

####Using``2(System.Linq.IQueryProvider,System.Linq.Expressions.Expression{System.Func{``1}},System.Linq.Expressions.Expression{System.Func{``1,System.Collections.Generic.IEnumerable{``0}}})
Generates a sequence that's dependent on a resource object whose lifetime is determined by the sequence usage duration.
> #####Parameters
> **provider:** Query provider.

> **resourceFactory:** Resource factory function.

> **enumerableFactory:** Enumerable factory function, having access to the obtained resource.

> #####Return value
> Sequence whose use controls the lifetime of the associated obtained resource.

####Repeat``1(System.Linq.IQueryProvider,``0)
Generates a sequence by repeating the given value infinitely.
> #####Parameters
> **provider:** Query provider.

> **value:** Value to repreat in the resulting sequence.

> #####Return value
> Sequence repeating the given value infinitely.

####Catch``2(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{``1,System.Collections.Generic.IEnumerable{``0}}})
Creates a sequence that corresponds to the source sequence, concatenating it with the sequence resulting from calling an exception handler function in case of an error.
> #####Parameters
> **source:** Source sequence.

> **handler:** Handler to invoke when an exception of the specified type occurs.

> #####Return value
> Source sequence, concatenated with an exception handler result sequence in case of an error.

####Catch``1(System.Linq.IQueryable{System.Collections.Generic.IEnumerable{``0}})
Creates a sequence by concatenating source sequences until a source sequence completes successfully.
> #####Parameters
> **sources:** Source sequences.

> #####Return value
> Sequence that continues to concatenate source sequences while errors occur.

####Catch``1(System.Linq.IQueryProvider,System.Collections.Generic.IEnumerable{``0}[])
Creates a sequence by concatenating source sequences until a source sequence completes successfully.
> #####Parameters
> **provider:** Query provider.

> **sources:** Source sequences.

> #####Return value
> Sequence that continues to concatenate source sequences while errors occur.

####Catch``1(System.Linq.IQueryable{``0},System.Collections.Generic.IEnumerable{``0})
Creates a sequence that returns the elements of the first sequence, switching to the second in case of an error.
> #####Parameters
> **first:** First sequence.

> **second:** Second sequence, concatenated to the result in case the first sequence completes exceptionally.

> #####Return value
> The first sequence, followed by the second sequence in case an error is produced.

####Finally``1(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Action})
Creates a sequence whose termination or disposal of an enumerator causes a finally action to be executed.
> #####Parameters
> **source:** Source sequence.

> **finallyAction:** Action to run upon termination of the sequence, or when an enumerator is disposed.

> #####Return value
> Source sequence with guarantees on the invocation of the finally action.

####OnErrorResumeNext``1(System.Linq.IQueryable{``0},System.Collections.Generic.IEnumerable{``0})
Creates a sequence that concatenates both given sequences, regardless of whether an error occurs.
> #####Parameters
> **first:** First sequence.

> **second:** Second sequence.

> #####Return value
> Sequence concatenating the elements of both sequences, ignoring errors.

####OnErrorResumeNext``1(System.Linq.IQueryProvider,System.Collections.Generic.IEnumerable{``0}[])
Creates a sequence that concatenates the given sequences, regardless of whether an error occurs in any of the sequences.
> #####Parameters
> **provider:** Query provider.

> **sources:** Source sequences.

> #####Return value
> Sequence concatenating the elements of the given sequences, ignoring errors.

####OnErrorResumeNext``1(System.Linq.IQueryable{System.Collections.Generic.IEnumerable{``0}})
Creates a sequence that concatenates the given sequences, regardless of whether an error occurs in any of the sequences.
> #####Parameters
> **sources:** Source sequences.

> #####Return value
> Sequence concatenating the elements of the given sequences, ignoring errors.

####Retry``1(System.Linq.IQueryable{``0})
Creates a sequence that retries enumerating the source sequence as long as an error occurs.
> #####Parameters
> **source:** Source sequence.

> #####Return value
> Sequence concatenating the results of the source sequence as long as an error occurs.

####Retry``1(System.Linq.IQueryable{``0},System.Int32)
Creates a sequence that retries enumerating the source sequence as long as an error occurs, with the specified maximum number of retries.
> #####Parameters
> **source:** Source sequence.

> **retryCount:** Maximum number of retries.

> #####Return value
> Sequence concatenating the results of the source sequence as long as an error occurs.

####While``1(System.Linq.IQueryProvider,System.Linq.Expressions.Expression{System.Func{System.Boolean}},System.Collections.Generic.IEnumerable{``0})
Generates an enumerable sequence by repeating a source sequence as long as the given loop condition holds.
> #####Parameters
> **provider:** Query provider.

> **condition:** Loop condition.

> **source:** Sequence to repeat while the condition evaluates true.

> #####Return value
> Sequence generated by repeating the given sequence while the condition evaluates to true.

####If``1(System.Linq.IQueryProvider,System.Linq.Expressions.Expression{System.Func{System.Boolean}},System.Collections.Generic.IEnumerable{``0},System.Collections.Generic.IEnumerable{``0})
Returns an enumerable sequence based on the evaluation result of the given condition.
> #####Parameters
> **provider:** Query provider.

> **condition:** Condition to evaluate.

> **thenSource:** Sequence to return in case the condition evaluates true.

> **elseSource:** Sequence to return in case the condition evaluates false.

> #####Return value
> Either of the two input sequences based on the result of evaluating the condition.

####If``1(System.Linq.IQueryProvider,System.Linq.Expressions.Expression{System.Func{System.Boolean}},System.Collections.Generic.IEnumerable{``0})
Returns an enumerable sequence if the evaluation result of the given condition is true, otherwise returns an empty sequence.
> #####Parameters
> **provider:** Query provider.

> **condition:** Condition to evaluate.

> **thenSource:** Sequence to return in case the condition evaluates true.

> #####Return value
> The given input sequence if the condition evaluates true; otherwise, an empty sequence.

####DoWhile``1(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{System.Boolean}})
Generates an enumerable sequence by repeating a source sequence as long as the given loop postcondition holds.
> #####Parameters
> **source:** Source sequence to repeat while the condition evaluates true.

> **condition:** Loop condition.

> #####Return value
> Sequence generated by repeating the given sequence until the condition evaluates to false.

####Case``2(System.Linq.IQueryProvider,System.Linq.Expressions.Expression{System.Func{``0}},System.Collections.Generic.IDictionary{``0,System.Collections.Generic.IEnumerable{``1}})
Returns a sequence from a dictionary based on the result of evaluating a selector function.
> #####Parameters
> **provider:** Query provider.

> **selector:** Selector function used to pick a sequence from the given sources.

> **sources:** Dictionary mapping selector values onto resulting sequences.

> #####Return value
> The source sequence corresponding with the evaluated selector value; otherwise, an empty sequence.

####Case``2(System.Linq.IQueryProvider,System.Linq.Expressions.Expression{System.Func{``0}},System.Collections.Generic.IDictionary{``0,System.Collections.Generic.IEnumerable{``1}},System.Collections.Generic.IEnumerable{``1})
Returns a sequence from a dictionary based on the result of evaluating a selector function, also specifying a default sequence.
> #####Parameters
> **provider:** Query provider.

> **selector:** Selector function used to pick a sequence from the given sources.

> **sources:** Dictionary mapping selector values onto resulting sequences.

> **defaultSource:** Default sequence to return in case there's no corresponding source for the computed selector value.

> #####Return value
> The source sequence corresponding with the evaluated selector value; otherwise, the default source.

####For``2(System.Linq.IQueryProvider,System.Collections.Generic.IEnumerable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IEnumerable{``1}}})
Generates a sequence by enumerating a source sequence, mapping its elements on result sequences, and concatenating those sequences.
> #####Parameters
> **provider:** Query provider.

> **source:** Source sequence.

> **resultSelector:** Result selector to evaluate for each iteration over the source.

> #####Return value
> Sequence concatenating the inner sequences that result from evaluating the result selector on elements from the source.

####Concat``1(System.Linq.IQueryable{System.Collections.Generic.IEnumerable{``0}})
Concatenates the input sequences.
> #####Parameters
> **sources:** Source sequences.

> #####Return value
> Sequence with the elements of the source sequences concatenated.

####Concat``1(System.Linq.IQueryProvider,System.Collections.Generic.IEnumerable{``0}[])
Concatenates the input sequences.
> #####Parameters
> **provider:** Query provider.

> **sources:** Source sequences.

> #####Return value
> Sequence with the elements of the source sequences concatenated.

####SelectMany``2(System.Linq.IQueryable{``0},System.Collections.Generic.IEnumerable{``1})
Projects each element of a sequence to an given sequence and flattens the resulting sequences into one sequence.
> #####Parameters
> **source:** A sequence of values to project.

> **other:** Inner sequence each source sequenec element is projected onto.

> #####Return value
> Sequence flattening the sequences that result from projecting elements in the source sequence.

####Hide``1(System.Linq.IQueryable{``0})
AsQueryable doesn't hide the object identity, and simply acts as a cast to the IQueryable<TSource> interface.
Hides the enumerable sequence object identity.
> #####Parameters
> **source:** Source sequence.

> #####Return value
> Enumerable sequence with the same behavior as the original, but hiding the source object identity.

####Do``1(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Action{``0}})
Lazily invokes an action for each value in the sequence.
> #####Parameters
> **source:** Source sequence.

> **onNext:** Action to invoke for each element.

> #####Return value
> Sequence exhibiting the specified side-effects upon enumeration.

####Do``1(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Action{``0}},System.Linq.Expressions.Expression{System.Action})
Lazily invokes an action for each value in the sequence, and executes an action for successful termination.
> #####Parameters
> **source:** Source sequence.

> **onNext:** Action to invoke for each element.

> **onCompleted:** Action to invoke on successful termination of the sequence.

> #####Return value
> Sequence exhibiting the specified side-effects upon enumeration.

####Do``1(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Action{``0}},System.Linq.Expressions.Expression{System.Action{System.Exception}})
Lazily invokes an action for each value in the sequence, and executes an action upon exceptional termination.
> #####Parameters
> **source:** Source sequence.

> **onNext:** Action to invoke for each element.

> **onError:** Action to invoke on exceptional termination of the sequence.

> #####Return value
> Sequence exhibiting the specified side-effects upon enumeration.

####Do``1(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Action{``0}},System.Linq.Expressions.Expression{System.Action{System.Exception}},System.Linq.Expressions.Expression{System.Action})
Lazily invokes an action for each value in the sequence, and executes an action upon successful or exceptional termination.
> #####Parameters
> **source:** Source sequence.

> **onNext:** Action to invoke for each element.

> **onError:** Action to invoke on exceptional termination of the sequence.

> **onCompleted:** Action to invoke on successful termination of the sequence.

> #####Return value
> Sequence exhibiting the specified side-effects upon enumeration.

####Do``1(System.Linq.IQueryable{``0},System.IObserver{``0})
Lazily invokes observer methods for each value in the sequence, and upon successful or exceptional termination.
> #####Parameters
> **source:** Source sequence.

> **observer:** Observer to invoke notification calls on.

> #####Return value
> Sequence exhibiting the side-effects of observer method invocation upon enumeration.

####Buffer``1(System.Linq.IQueryable{``0},System.Int32)
Generates a sequence of non-overlapping adjacent buffers over the source sequence.
> #####Parameters
> **source:** Source sequence.

> **count:** Number of elements for allocated buffers.

> #####Return value
> Sequence of buffers containing source sequence elements.

####Buffer``1(System.Linq.IQueryable{``0},System.Int32,System.Int32)
Generates a sequence of buffers over the source sequence, with specified length and possible overlap.
> #####Parameters
> **source:** Source sequence.

> **count:** Number of elements for allocated buffers.

> **skip:** Number of elements to skip between the start of consecutive buffers.

> #####Return value
> Sequence of buffers containing source sequence elements.

####IgnoreElements``1(System.Linq.IQueryable{``0})
Ignores all elements in the source sequence.
> #####Parameters
> **source:** Source sequence.

> #####Return value
> Source sequence without its elements.

####Distinct``2(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}})
Returns elements with a distinct key value by using the default equality comparer to compare key values.
> #####Parameters
> **source:** Source sequence.

> **keySelector:** Key selector.

> #####Return value
> Sequence that contains the elements from the source sequence with distinct key values.

####Distinct``2(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IEqualityComparer{``1})
Returns elements with a distinct key value by using the specified equality comparer to compare key values.
> #####Parameters
> **source:** Source sequence.

> **keySelector:** Key selector.

> **comparer:** Comparer used to compare key values.

> #####Return value
> Sequence that contains the elements from the source sequence with distinct key values.

####DistinctUntilChanged``1(System.Linq.IQueryable{``0})
Returns consecutive distinct elements by using the default equality comparer to compare values.
> #####Parameters
> **source:** Source sequence.

> #####Return value
> Sequence without adjacent non-distinct elements.

####DistinctUntilChanged``1(System.Linq.IQueryable{``0},System.Collections.Generic.IEqualityComparer{``0})
Returns consecutive distinct elements by using the specified equality comparer to compare values.
> #####Parameters
> **source:** Source sequence.

> **comparer:** Comparer used to compare values.

> #####Return value
> Sequence without adjacent non-distinct elements.

####DistinctUntilChanged``2(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}})
Returns consecutive distinct elements based on a key value by using the specified equality comparer to compare key values.
> #####Parameters
> **source:** Source sequence.

> **keySelector:** Key selector.

> #####Return value
> Sequence without adjacent non-distinct elements.

####DistinctUntilChanged``2(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Collections.Generic.IEqualityComparer{``1})
Returns consecutive distinct elements based on a key value by using the specified equality comparer to compare key values.
> #####Parameters
> **source:** Source sequence.

> **keySelector:** Key selector.

> **comparer:** Comparer used to compare key values.

> #####Return value
> Sequence without adjacent non-distinct elements.

####Expand``1(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,System.Collections.Generic.IEnumerable{``0}}})
Expands the sequence by recursively applying a selector function.
> #####Parameters
> **source:** Source sequence.

> **selector:** Selector function to retrieve the next sequence to expand.

> #####Return value
> Sequence with results from the recursive expansion of the source sequence.

####StartWith``1(System.Linq.IQueryable{``0},``0[])
Returns the source sequence prefixed with the specified value.
> #####Parameters
> **source:** Source sequence.

> **values:** Values to prefix the sequence with.

> #####Return value
> Sequence starting with the specified prefix value, followed by the source sequence.

####Scan``2(System.Linq.IQueryable{``0},``1,System.Linq.Expressions.Expression{System.Func{``1,``0,``1}})
Generates a sequence of accumulated values by scanning the source sequence and applying an accumulator function.
> #####Parameters
> **source:** Source sequence.

> **seed:** Accumulator seed value.

> **accumulator:** Accumulation function to apply to the current accumulation value and each element of the sequence.

> #####Return value
> Sequence with all intermediate accumulation values resulting from scanning the sequence.

####Scan``1(System.Linq.IQueryable{``0},System.Linq.Expressions.Expression{System.Func{``0,``0,``0}})
Generates a sequence of accumulated values by scanning the source sequence and applying an accumulator function.
> #####Parameters
> **source:** Source sequence.

> **accumulator:** Accumulation function to apply to the current accumulation value and each element of the sequence.

> #####Return value
> Sequence with all intermediate accumulation values resulting from scanning the sequence.

####TakeLast``1(System.Linq.IQueryable{``0},System.Int32)
Returns a specified number of contiguous elements from the end of the sequence.
> #####Parameters
> **source:** Source sequence.

> **count:** The number of elements to take from the end of the sequence.

> #####Return value
> Sequence with the specified number of elements counting from the end of the source sequence.

####SkipLast``1(System.Linq.IQueryable{``0},System.Int32)
Bypasses a specified number of contiguous elements from the end of the sequence and returns the remaining elements.
> #####Parameters
> **source:** Source sequence.

> **count:** The number of elements to skip from the end of the sequence before returning the remaining elements.

> #####Return value
> Sequence bypassing the specified number of elements counting from the end of the source sequence.

####Repeat``1(System.Linq.IQueryable{``0})
Repeats and concatenates the source sequence infinitely.
> #####Parameters
> **source:** Source sequence.

> #####Return value
> Sequence obtained by concatenating the source sequence to itself infinitely.

####Repeat``1(System.Linq.IQueryable{``0},System.Int32)
Repeats and concatenates the source sequence the given number of times.
> #####Parameters
> **source:** Source sequence.

> **count:** Number of times to repeat the source sequence.

> #####Return value
> Sequence obtained by concatenating the source sequence to itself the specified number of times.

####Empty``1(System.Linq.IQueryProvider)
Returns a sequence with no elements.
> #####Parameters
> **provider:** Query provider.

> #####Return value
> Sequence with no elements.

####Range(System.Linq.IQueryProvider,System.Int32,System.Int32)
Generates a sequence of integral numbers within a specified range.
> #####Parameters
> **provider:** Query provider.

> **start:** The value of the first integer in the sequence.

> **count:** The number of sequential integers to generate.

> #####Return value
> Sequence that contains a range of sequential integral numbers.

####Repeat``1(System.Linq.IQueryProvider,``0,System.Int32)
Generates a sequence that contains one repeated value.
> #####Parameters
> **provider:** Query provider.

> **element:** The value to be repeated.

> **count:** The number of times to repeat the value in the generated sequence.

> #####Return value
> Sequence that contains a repeated value.