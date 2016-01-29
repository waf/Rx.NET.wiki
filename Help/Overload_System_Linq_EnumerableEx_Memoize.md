# EnumerableEx.Memoize Method 
 


## Overload List
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_System_Linq_EnumerableEx_Memoize__1">Memoize(TSource)(IEnumerable(TSource))</a></td><td>
Creates a buffer with a view over the source sequence, causing each enumerator to obtain access to all of the sequence's elements without causing multiple enumerations over the source.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_System_Linq_EnumerableEx_Memoize__2">Memoize(TSource, TResult)(IEnumerable(TSource), Func(IEnumerable(TSource), IEnumerable(TResult)))</a></td><td>
Memoizes the source sequence within a selector function where each enumerator can get access to all of the sequence's elements without causing multiple enumerations over the source.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_System_Linq_EnumerableEx_Memoize__1_1">Memoize(TSource)(IEnumerable(TSource), Int32)</a></td><td>
Creates a buffer with a view over the source sequence, causing a specified number of enumerators to obtain access to all of the sequence's elements without causing multiple enumerations over the source.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_System_Linq_EnumerableEx_Memoize__2_1">Memoize(TSource, TResult)(IEnumerable(TSource), Int32, Func(IEnumerable(TSource), IEnumerable(TResult)))</a></td><td>
Memoizes the source sequence within a selector function where a specified number of enumerators can get access to all of the sequence's elements without causing multiple enumerations over the source.</td></tr></table>&nbsp;
<a href="#enumerableex.memoize-method">Back to Top</a>

## See Also


#### Reference
<a href="T_System_Linq_EnumerableEx">EnumerableEx Class</a><br /><a href="N_System_Linq">System.Linq Namespace</a><br />