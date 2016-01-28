#System.Interactive.Async.Providers


##Linq.AsyncEnumerableExecutor`1
            
Provides functionality to evaluate an expression tree representation of a computation over asynchronous enumerable sequences.
            The type of the elements in the sequence.
        
###Methods


####Constructor
Creates a new execution helper instance for the specified expression tree representing a computation over asynchronous enumerable sequences.
> #####Parameters
> **expression:** Expression tree representing a computation over asynchronous enumerable sequences.


####ExecuteAsync(System.Threading.CancellationToken)
Evaluated the expression tree.
> #####Parameters
> **token:** Token to cancel the evaluation.

> #####Return value
> Task representing the evaluation of the expression tree.

##Linq.AsyncEnumerableQuery
            
Representation of an asynchronous enumerable sequence using an expression tree.
        
###Properties

####Enumerable
Gets the enumerable sequence obtained from evaluating the expression tree.
####Expression
Gets the expression tree representing the asynchronous enumerable sequence.
####
Gets the type of the elements in the sequence.
####
Gets the expression representing the sequence.
####
Gets the query provider used to execute the sequence.
####
Gets the enumerable sequence obtained from evaluating the expression tree.
####
Gets the expression tree representing the asynchronous enumerable sequence.
###Methods


####Constructor
Creates a new asynchronous enumerable sequence represented by the specified expression tree.
> #####Parameters
> **expression:** The expression tree representing the asynchronous enumerable sequence.


####Constructor
Creates a new asynchronous enumerable sequence by wrapping the specified sequence in an expression tree representation.
> #####Parameters
> **enumerable:** The asynchronous enumerable sequence to represent using an expression tree.


####
Creates a new asynchronous enumerable sequence represented by an expression tree.
> #####Parameters
> **expression:** The expression tree representing the asynchronous enumerable sequence.

> #####Return value
> Asynchronous enumerable sequence represented by the specified expression tree.

####
Executes an expression tree representing a computation over asynchronous enumerable sequences.
> #####Parameters
> **expression:** The expression tree to evaluate.

> **token:** Cancellation token used to cancel the evaluation.

> #####Return value
> Task representing the result of evaluating the specified expression tree.

####
Gets an enumerator to enumerate the elements in the sequence.
> #####Return value
> A new enumerator instance used to enumerate the elements in the sequence.

####
Gets a string representation of the enumerable sequence.
> #####Return value
> String representation of the enumerable sequence.

##Linq.AsyncEnumerableQuery`1
            
Representation of an asynchronous enumerable sequence using an expression tree.
            The type of the elements in the sequence.
        
###Properties

####System#Linq#IAsyncQueryable#ElementType
Gets the type of the elements in the sequence.
####System#Linq#IAsyncQueryable#Expression
Gets the expression representing the sequence.
####System#Linq#IAsyncQueryable#Provider
Gets the query provider used to execute the sequence.
####Enumerable
Gets the enumerable sequence obtained from evaluating the expression tree.
####Expression
Gets the expression tree representing the asynchronous enumerable sequence.
###Methods


####Constructor
Creates a new asynchronous enumerable sequence represented by the specified expression tree.
> #####Parameters
> **expression:** The expression tree representing the asynchronous enumerable sequence.


####Constructor
Creates a new asynchronous enumerable sequence by wrapping the specified sequence in an expression tree representation.
> #####Parameters
> **enumerable:** The asynchronous enumerable sequence to represent using an expression tree.


####System#Linq#IAsyncQueryProvider#CreateQuery``1(System.Linq.Expressions.Expression)
Creates a new asynchronous enumerable sequence represented by an expression tree.
> #####Parameters
> **expression:** The expression tree representing the asynchronous enumerable sequence.

> #####Return value
> Asynchronous enumerable sequence represented by the specified expression tree.

####System#Linq#IAsyncQueryProvider#ExecuteAsync``1(System.Linq.Expressions.Expression,System.Threading.CancellationToken)
Executes an expression tree representing a computation over asynchronous enumerable sequences.
> #####Parameters
> **expression:** The expression tree to evaluate.

> **token:** Cancellation token used to cancel the evaluation.

> #####Return value
> Task representing the result of evaluating the specified expression tree.

####GetEnumerator
Gets an enumerator to enumerate the elements in the sequence.
> #####Return value
> A new enumerator instance used to enumerate the elements in the sequence.

####ToString
Gets a string representation of the enumerable sequence.
> #####Return value
> String representation of the enumerable sequence.

##Linq.AsyncEnumerableRewriter
            
Rewrites an expression tree representation using AsyncQueryable methods to the corresponding AsyncEnumerable equivalents.
        

##Linq.AsyncQueryable
            
Provides a set of extension methods for asynchronous enumerable sequences represented using expression trees.
        
###Methods


####AsAsyncQueryable``1(System.Collections.Generic.IAsyncEnumerable{``0})
Converts the specified asynchronous enumerable sequence to an expression representation.
> #####Parameters
> **source:** The asynchronous enumerable sequence to represent using an expression tree.

> #####Return value
> An asynchronous enumerable sequence using an expression tree to represent the specified asynchronous enumerable sequence.

##Linq.IAsyncQueryable
            
Asynchronous enumerable sequence represented by an expression tree.
        
###Properties

####ElementType
Gets the type of the elements in the sequence.
####Expression
Gets the expression representing the sequence.
####Provider
Gets the query provider used to execute the sequence.

##Linq.IAsyncQueryable`1
            
Asynchronous enumerable sequence represented by an expression tree.
            The type of the elements in the sequence.
        

##Linq.IAsyncQueryProvider
            
Represents a query provider for asynchronous enumerable sequences.
        
###Methods


####CreateQuery``1(System.Linq.Expressions.Expression)
Creates a new asynchronous enumerable sequence represented by an expression tree.
> #####Parameters
> **expression:** The expression tree representing the asynchronous enumerable sequence.

> #####Return value
> Asynchronous enumerable sequence represented by the specified expression tree.

####ExecuteAsync``1(System.Linq.Expressions.Expression,System.Threading.CancellationToken)
Executes an expression tree representing a computation over asynchronous enumerable sequences.
> #####Parameters
> **expression:** The expression tree to evaluate.

> **token:** Cancellation token used to cancel the evaluation.

> #####Return value
> Task representing the result of evaluating the specified expression tree.

##Linq.IOrderedAsyncQueryable
            
Ordered asynchronous enumerable sequence represented by an expression tree.
        

##Linq.IOrderedAsyncQueryable`1
            
Ordered asynchronous enumerable sequence represented by an expression tree.
            The type of the elements in the sequence.
        