
# System.Interactive.Async.Providers


## T:System.Linq.AsyncEnumerableExecutor`1

Provides functionality to evaluate an expression tree representation of a computation over asynchronous enumerable sequences.


### M:System.Linq.AsyncEnumerableExecutor`1.#ctor(expression)

Creates a new execution helper instance for the specified expression tree representing a computation over asynchronous enumerable sequences.

| Name | Description |
| ---- | ----------- |
| expression | *System.Linq.Expressions.Expression*<br>Expression tree representing a computation over asynchronous enumerable sequences. |

### M:System.Linq.AsyncEnumerableExecutor`1.ExecuteAsync(token)

Evaluated the expression tree.

| Name | Description |
| ---- | ----------- |
| token | *System.Threading.CancellationToken*<br>Token to cancel the evaluation. |


#### Returns

Task representing the evaluation of the expression tree.


## T:System.Linq.AsyncEnumerableQuery

Representation of an asynchronous enumerable sequence using an expression tree.


### P:System.Linq.AsyncEnumerableQuery.Enumerable

Gets the enumerable sequence obtained from evaluating the expression tree.


### P:System.Linq.AsyncEnumerableQuery.Expression

Gets the expression tree representing the asynchronous enumerable sequence.


## T:System.Linq.AsyncEnumerableQuery`1

Representation of an asynchronous enumerable sequence using an expression tree.


### M:System.Linq.AsyncEnumerableQuery`1.#ctor(enumerable)

Creates a new asynchronous enumerable sequence by wrapping the specified sequence in an expression tree representation.

| Name | Description |
| ---- | ----------- |
| enumerable | *System.Collections.Generic.IAsyncEnumerable{`0}*<br>The asynchronous enumerable sequence to represent using an expression tree. |

### M:System.Linq.AsyncEnumerableQuery`1.#ctor(expression)

Creates a new asynchronous enumerable sequence represented by the specified expression tree.

| Name | Description |
| ---- | ----------- |
| expression | *System.Linq.Expressions.Expression*<br>The expression tree representing the asynchronous enumerable sequence. |

### P:System.Linq.AsyncEnumerableQuery`1.Enumerable

Gets the enumerable sequence obtained from evaluating the expression tree.


### P:System.Linq.AsyncEnumerableQuery`1.Expression

Gets the expression tree representing the asynchronous enumerable sequence.


### M:System.Linq.AsyncEnumerableQuery`1.GetEnumerator

Gets an enumerator to enumerate the elements in the sequence.


#### Returns

A new enumerator instance used to enumerate the elements in the sequence.


### P:System.Linq.AsyncEnumerableQuery`1.System#Linq#IAsyncQueryable#ElementType

Gets the type of the elements in the sequence.


### P:System.Linq.AsyncEnumerableQuery`1.System#Linq#IAsyncQueryable#Expression

Gets the expression representing the sequence.


### P:System.Linq.AsyncEnumerableQuery`1.System#Linq#IAsyncQueryable#Provider

Gets the query provider used to execute the sequence.


### M:System.Linq.AsyncEnumerableQuery`1.System#Linq#IAsyncQueryProvider#CreateQuery``1(expression)

Creates a new asynchronous enumerable sequence represented by an expression tree.

| Name | Description |
| ---- | ----------- |
| expression | *System.Linq.Expressions.Expression*<br>The expression tree representing the asynchronous enumerable sequence. |


#### Returns

Asynchronous enumerable sequence represented by the specified expression tree.


### M:System.Linq.AsyncEnumerableQuery`1.System#Linq#IAsyncQueryProvider#ExecuteAsync``1(expression, token)

Executes an expression tree representing a computation over asynchronous enumerable sequences.

| Name | Description |
| ---- | ----------- |
| expression | *System.Linq.Expressions.Expression*<br>The expression tree to evaluate. |
| token | *System.Threading.CancellationToken*<br>Cancellation token used to cancel the evaluation. |


#### Returns

Task representing the result of evaluating the specified expression tree.


### M:System.Linq.AsyncEnumerableQuery`1.ToString

Gets a string representation of the enumerable sequence.


#### Returns

String representation of the enumerable sequence.


## T:System.Linq.AsyncEnumerableRewriter

Rewrites an expression tree representation using AsyncQueryable methods to the corresponding AsyncEnumerable equivalents.


## T:System.Linq.AsyncQueryable

Provides a set of extension methods for asynchronous enumerable sequences represented using expression trees.


### M:System.Linq.AsyncQueryable.AsAsyncQueryable``1(source)

Converts the specified asynchronous enumerable sequence to an expression representation.

| Name | Description |
| ---- | ----------- |
| source | *System.Collections.Generic.IAsyncEnumerable{``0}*<br>The asynchronous enumerable sequence to represent using an expression tree. |


#### Returns

An asynchronous enumerable sequence using an expression tree to represent the specified asynchronous enumerable sequence.


## T:System.Linq.IAsyncQueryable

Asynchronous enumerable sequence represented by an expression tree.


### P:System.Linq.IAsyncQueryable.ElementType

Gets the type of the elements in the sequence.


### P:System.Linq.IAsyncQueryable.Expression

Gets the expression representing the sequence.


### P:System.Linq.IAsyncQueryable.Provider

Gets the query provider used to execute the sequence.


## T:System.Linq.IAsyncQueryable`1

Asynchronous enumerable sequence represented by an expression tree.


## T:System.Linq.IAsyncQueryProvider

Represents a query provider for asynchronous enumerable sequences.


### M:System.Linq.IAsyncQueryProvider.CreateQuery``1(expression)

Creates a new asynchronous enumerable sequence represented by an expression tree.

| Name | Description |
| ---- | ----------- |
| expression | *System.Linq.Expressions.Expression*<br>The expression tree representing the asynchronous enumerable sequence. |


#### Returns

Asynchronous enumerable sequence represented by the specified expression tree.


### M:System.Linq.IAsyncQueryProvider.ExecuteAsync``1(expression, token)

Executes an expression tree representing a computation over asynchronous enumerable sequences.

| Name | Description |
| ---- | ----------- |
| expression | *System.Linq.Expressions.Expression*<br>The expression tree to evaluate. |
| token | *System.Threading.CancellationToken*<br>Cancellation token used to cancel the evaluation. |


#### Returns

Task representing the result of evaluating the specified expression tree.


## T:System.Linq.IOrderedAsyncQueryable

Ordered asynchronous enumerable sequence represented by an expression tree.


## T:System.Linq.IOrderedAsyncQueryable`1

Ordered asynchronous enumerable sequence represented by an expression tree.

