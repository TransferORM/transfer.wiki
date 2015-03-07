<h2>Transactions and Transfer</h2>

<p>The following gives an outline on how to manage Transactions with Transfer, some of the issues that are faced, and how they are resolved with Transfer.
</p>
<a id="The_Problem" name="The_Problem"></a><h3>The Problem</h3>

<p>There are two issues I was trying to solve with Transfer Transaction support, so let&#39;s look at a common Transfer Transaction scenario and see what the problems are.
Say we have a <a class="externallink" href="/web/20120330010509/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html">TransferObject</a> named &#39;Foo&#39;, and we have a Service, named &#39;FooService&#39;.  We may have some code that looks like:
</p>
<p /><pre class="code">
<strong><font color="#7F0055">&#60;cffunction</font></strong> name=<font color="#2A00FF">&#34;saveFoo&#34;</font> hint=<font color="#2A00FF">&#34;saves Foo, and its children&#34;</font> access=<font color="#2A00FF">&#34;public&#34;</font> returntype=<font color="#2A00FF">&#34;void&#34;</font> output=<font color="#2A00FF">&#34;false&#34;</font><font color="#7F0055">&#62;</font>
    <strong><font color="#7F0055">&#60;cfargument</font></strong> name=<font color="#2A00FF">&#34;foo&#34;</font> hint=<font color="#2A00FF">&#34;The foo&#34;</font> type=<font color="#2A00FF">&#34;Foo&#34;</font> required=<font color="#2A00FF">&#34;Yes&#34;</font><font color="#7F0055">&#62;</font>
    <strong><font color="#7F0055">&#60;cfset</font></strong> <b><font color="#7F0055">var</font></b> children = arguments.foo.getFooChildrenArray() <font color="#7F0055">/&#62;</font>
    <strong><font color="#7F0055">&#60;cfset</font></strong> <b><font color="#7F0055">var</font></b> child = 0 <font color="#7F0055">/&#62;</font>

    <strong><font color="#7F0055">&#60;cftransaction&#62;</font></strong>
        <strong><font color="#7F0055">&#60;cfset</font></strong> getTransfer().save(arguments.foo, <b><font color="#7F0055">false</font></b>) <font color="#7F0055">/&#62;</font>
        <strong><font color="#7F0055">&#60;cfloop</font></strong> array=<font color="#2A00FF">&#34;#children#&#34;</font> index=<font color="#2A00FF">&#34;child&#34;</font><font color="#7F0055">&#62;</font>
            <strong><font color="#7F0055">&#60;cfset</font></strong> getTransfer().save(child, <b><font color="#7F0055">false</font></b>) <font color="#7F0055">/&#62;</font>
        <strong><font color="#7F0055">&#60;/cfloop&#62;</font></strong>
    <strong><font color="#7F0055">&#60;/cftransaction&#62;</font></strong>
<strong><font color="#7F0055">&#60;/cffunction&#62;</font></strong>
</pre>

<p>In which we save Foo, and its many FooChildren, and we wrap it in a &#60;cftransaction&#62;, so that if anything goes wrong, the whole set of data gets rolled back.
</p>
<p>Now, there are two issues with this scenario that need to be addressed:
</p>
<a id="Nested_Transactions" name="Nested_Transactions"></a><h4>Nested Transactions</h4>
<p>You can&#39;t nest the saveFoo() call inside another Transaction block.  i.e. code that looks like:
</p>
<p /><pre class="code">
<strong><font color="#7F0055">&#60;cffunction</font></strong> name=<font color="#2A00FF">&#34;saveFooParent&#34;</font> hint=<font color="#2A00FF">&#34;saving a Foo Parent&#34;</font> access=<font color="#2A00FF">&#34;public&#34;</font> returntype=<font color="#2A00FF">&#34;void&#34;</font> output=<font color="#2A00FF">&#34;false&#34;</font><font color="#7F0055">&#62;</font>
    <strong><font color="#7F0055">&#60;cfargument</font></strong> name=<font color="#2A00FF">&#34;fooParent&#34;</font> hint=<font color="#2A00FF">&#34;The foo&#34;</font> type=<font color="#2A00FF">&#34;FooParent&#34;</font> required=<font color="#2A00FF">&#34;Yes&#34;</font><font color="#7F0055">&#62;</font>
    <strong><font color="#7F0055">&#60;cftransaction&#62;</font></strong>
        <strong><font color="#7F0055">&#60;cfif</font></strong> arguments.fooParent.hasFoo()<font color="#7F0055">&#62;</font>
            <strong><font color="#7F0055">&#60;cfset</font></strong> saveFoo(arguments.fooParent.getFoo(), <b><font color="#7F0055">false</font></b>) <font color="#7F0055">/&#62;</font>
        <strong><font color="#7F0055">&#60;/cfif&#62;</font></strong>
        <strong><font color="#7F0055">&#60;cfset</font></strong> getTransfer().save(arguments.fooParent, <b><font color="#7F0055">false</font></b>) <font color="#7F0055">/&#62;</font>
    <strong><font color="#7F0055">&#60;cftransaction&#62;</font></strong>
<strong><font color="#7F0055">&#60;/cffunction&#62;</font></strong>
</pre>

<p>This will throw an error, as ColdFusion won&#39;t allow you to nest &#60;cftransaction&#62; blocks.  We could write something similar to what Transfer already does, and pass a boolean to the save method to tell it whether or not to use an inner transaction, but this is cumbersome, and depending on your application architecture, you may not be in a position to know if a given method is in a transaction.
</p>
<a id="Cache_Synchronisation" name="Cache_Synchronisation"></a><h4>Cache Synchronisation</h4>
<p>Cache synchronisation is a real problem when database data rolls back, and the Transfer cache stays the same.
</p>
<p>i.e. If we look at the saveFoo() method above, if the data on Foo has been updated, but something goes wrong when saving the children, then the data for Foo gets rolled back along with everything else, but the cache stays the same, which can be a very bad thing, as your object data is totally out of sync with your database (and not when you want it to be).
</p>
<a id="The_Solution" name="The_Solution"></a><h3>The Solution</h3>

<p>So what is the solution? The solution is to use the new <a class="externallink" href="/web/20120330010509/http://docs.transfer-orm.com/html/transferapi/transfer/com/sql/transaction/Transaction.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/sql/transaction/Transaction.html">Transfer Transaction Object</a>!
</p>
<p>The Transaction object provides both:
</p>

<ol>
<li>Nested Transaction support.<br/>If a Transaction wraps another Transaction, the inner transaction just becomes merged with the outer, as if it was just one big Transaction.
</li>
<li>Transfer cache synchronisation <br/>If anything goes wrong in your Transaction, then Transfer will automatically discard any object whose data was modified during that Transaction.
</li></ol>

<p>So let&#39;s look at how we can use the <a class="externallink" href="/web/20120330010509/http://docs.transfer-orm.com/html/transferapi/transfer/com/sql/transaction/Transaction.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/sql/transaction/Transaction.html">Transaction</a> object.  First of all, how do we get it? Very simply, it&#39;s available from the <a class="externallink" href="/web/20120330010509/http://docs.transfer-orm.com/html/transferapi/transfer/TransferFactory.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/TransferFactory.html">TransferFactory</a>, so can now go:
</p>
<p /><pre class="code">
<strong><font color="#7F0055">&#60;cfscript&#62;</font></strong>
    transaction = application.transferFactory.getTransaction();
<strong><font color="#7F0055">&#60;/cfscript&#62;</font></strong>
</pre>

<p>And get access to the Transaction object.  On a side note, the reason it is accessible from the TransferFactory, and not Transfer, is because it is not specifically tied to Transfer.  You can use this Transaction object with anything that requires a &#60;cftransaction&#62; wrapped around it.
</p>
<p>There are three different ways you can use the Transaction object, and will look at them all, in regards to the example we gave above.
</p>
<a id="Direct_Execution" name="Direct_Execution"></a><h4>Direct Execution</h4>
<p>The first one is the simplest:
</p>
<p /><pre class="code">
transaction.execute(component, methodName, [arguments])
</pre>

<p>This simply executes a given method (even private ones!) on a given component, with an optional struct of arguments, and automatically wraps the method call <i>in a transaction!</i>
</p>
<p>In the instance of above, we would have to change our code to look something like:
</p>
<p /><pre class="code">
<strong><font color="#7F0055">&#60;cffunction</font></strong> name=<font color="#2A00FF">&#34;saveFoo&#34;</font> hint=<font color="#2A00FF">&#34;saves Foo, and its children&#34;</font> access=<font color="#2A00FF">&#34;public&#34;</font> returntype=<font color="#2A00FF">&#34;void&#34;</font> output=<font color="#2A00FF">&#34;false&#34;</font><font color="#7F0055">&#62;</font>
    <strong><font color="#7F0055">&#60;cfargument</font></strong> name=<font color="#2A00FF">&#34;foo&#34;</font> hint=<font color="#2A00FF">&#34;The foo&#34;</font> type=<font color="#2A00FF">&#34;Foo&#34;</font> required=<font color="#2A00FF">&#34;Yes&#34;</font><font color="#7F0055">&#62;</font>
    <strong><font color="#7F0055">&#60;cfset</font></strong> getTransaction().execute(<b><font color="#7F0055">this</font></b>, <font color="#2A00FF">&#34;_saveFoo&#34;</font>, arguments)<font color="#7F0055">&#62;</font>
<strong><font color="#7F0055">&#60;/cffunction&#62;</font></strong>

<strong><font color="#7F0055">&#60;cffunction</font></strong> name=<font color="#2A00FF">&#34;_saveFoo&#34;</font> hint=<font color="#2A00FF">&#34;saves Foo, and its children&#34;</font> access=<font color="#2A00FF">&#34;public&#34;</font> returntype=<font color="#2A00FF">&#34;void&#34;</font> output=<font color="#2A00FF">&#34;false&#34;</font><font color="#7F0055">&#62;</font>
    <strong><font color="#7F0055">&#60;cfargument</font></strong> name=<font color="#2A00FF">&#34;foo&#34;</font> hint=<font color="#2A00FF">&#34;The foo&#34;</font> type=<font color="#2A00FF">&#34;Foo&#34;</font> required=<font color="#2A00FF">&#34;Yes&#34;</font><font color="#7F0055">&#62;</font>
    <strong><font color="#7F0055">&#60;cfset</font></strong> <b><font color="#7F0055">var</font></b> children = arguments.foo.getFooChildrenArray() <font color="#7F0055">/&#62;</font>
    <strong><font color="#7F0055">&#60;cfset</font></strong> <b><font color="#7F0055">var</font></b> child = 0 <font color="#7F0055">/&#62;</font>

    <strong><font color="#7F0055">&#60;cfset</font></strong> getTransfer().save(arguments.foo) <font color="#7F0055">/&#62;</font>
    <strong><font color="#7F0055">&#60;cfloop</font></strong> array=<font color="#2A00FF">&#34;#children#&#34;</font> index=<font color="#2A00FF">&#34;child&#34;</font><font color="#7F0055">&#62;</font>
        <strong><font color="#7F0055">&#60;cfset</font></strong> getTransfer().save(child) <font color="#7F0055">/&#62;</font>
    <strong><font color="#7F0055">&#60;/cfloop&#62;</font></strong>

<strong><font color="#7F0055">&#60;/cffunction&#62;</font></strong>
</pre>

<p>So the above code would execute the method _saveFoo, wrapped out in our nesting-safe Transaction.  Pretty cool, but a bit cludgy as we have to implement a second method.
</p>
<p><div class="cbox_messagebox_info"><p class="cbox_messagebox">This type of Transaction handing is best suited for Transient objects, such as inside Decorators</p></div>
</p>
<a id="Aspect_Oriented_Programming" name="Aspect_Oriented_Programming"></a><h4>Aspect Oriented Programming</h4>

<p>I think we can do better, and in fact we can, using the second method.
</p>
<p /><pre class="code">
transaction.advise(component, <b><font color="#7F0055">function</font></b>)
</pre>

<p>For those of you who are familiar with Aspect Oriented Programming (AOP), this method takes the component, and the function itself, and wraps a nesting-safe Transaction advise around the function that has been passed in.
If that was a little high level, to give an example, I could change the FooService to be:
</p>
<p /><pre class="code">
<strong><font color="#7F0055">&#60;cffunction</font></strong> name=<font color="#2A00FF">&#34;init&#34;</font> hint=<font color="#2A00FF">&#34;saves Foo, and its children&#34;</font> access=<font color="#2A00FF">&#34;public&#34;</font> returntype=<font color="#2A00FF">&#34;void&#34;</font> output=<font color="#2A00FF">&#34;false&#34;</font><font color="#7F0055">&#62;</font>
    <strong><font color="#7F0055">&#60;cfargument</font></strong> name=<font color="#2A00FF">&#34;transaction&#34;</font> hint=<font color="#2A00FF">&#34;The transaction object&#34;</font> type=<font color="#2A00FF">&#34;transfer.com.sql.transaction.Transaction&#34;</font> required=<font color="#2A00FF">&#34;Yes&#34;</font><font color="#7F0055">&#62;</font>

    <strong><font color="#7F0055">&#60;cfset</font></strong> arguments.transaction.advise(<b><font color="#7F0055">this</font></b>, saveFoo) <font color="#7F0055">/&#62;</font>
<strong><font color="#7F0055">&#60;/cffunction&#62;</font></strong>

<strong><font color="#7F0055">&#60;cffunction</font></strong> name=<font color="#2A00FF">&#34;saveFoo&#34;</font> hint=<font color="#2A00FF">&#34;saves Foo, and its children&#34;</font> access=<font color="#2A00FF">&#34;public&#34;</font> returntype=<font color="#2A00FF">&#34;void&#34;</font> output=<font color="#2A00FF">&#34;false&#34;</font><font color="#7F0055">&#62;</font>
    <strong><font color="#7F0055">&#60;cfargument</font></strong> name=<font color="#2A00FF">&#34;foo&#34;</font> hint=<font color="#2A00FF">&#34;The foo&#34;</font> type=<font color="#2A00FF">&#34;Foo&#34;</font> required=<font color="#2A00FF">&#34;Yes&#34;</font><font color="#7F0055">&#62;</font>
    <strong><font color="#7F0055">&#60;cfset</font></strong> <b><font color="#7F0055">var</font></b> children = arguments.foo.getFooChildrenArray() <font color="#7F0055">/&#62;</font>
    <strong><font color="#7F0055">&#60;cfset</font></strong> <b><font color="#7F0055">var</font></b> child = 0 <font color="#7F0055">/&#62;</font>

    <strong><font color="#7F0055">&#60;cfset</font></strong> getTransfer().save(arguments.foo) <font color="#7F0055">/&#62;</font>
    <strong><font color="#7F0055">&#60;cfloop</font></strong> array=<font color="#2A00FF">&#34;#children#&#34;</font> index=<font color="#2A00FF">&#34;child&#34;</font><font color="#7F0055">&#62;</font>
        <strong><font color="#7F0055">&#60;cfset</font></strong> getTransfer().save(child) <font color="#7F0055">/&#62;</font>
    <strong><font color="#7F0055">&#60;/cfloop&#62;</font></strong>
<strong><font color="#7F0055">&#60;/cffunction&#62;</font></strong>
</pre>

<p>So what happens at init() time, the original saveFoo() is wrapped up in a nesting-safe transaction, and you don&#39;t have to write much extra code, except to remove the old &#60;cftransaction&#62; tags, and tell the <a class="externallink" href="/web/20120330010509/http://docs.transfer-orm.com/html/transferapi/transfer/com/sql/transaction/Transaction.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/sql/transaction/Transaction.html">Transaction</a> object what methods to advise.  Much better than the first way, and it works on both private and public methods.
</p>
<p>So the above, is very nice, however, what happens if we have a lot of functions we want to <a class="externallink" href="/web/20120330010509/http://docs.transfer-orm.com/html/transferapi/transfer/com/sql/transaction/Transaction.html#advise()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/sql/transaction/Transaction.html#advise()">advise()</a>?  Well, the third way of using the Transaction Object is handy for that!
</p>
<p /><pre class="code">
transaction.advise(component, regex, [debug])
</pre>

<p>With this approach, we can apply the Transaction advise to all methods, both public and private whose name matches the given regular expression.
</p>
<p>For example, if we want to apply Transaction advice to every method that starts with &#39;save&#39; in our FooService, we would just need to have our FooService written like:
</p>
<p /><pre class="code">
<strong><font color="#7F0055">&#60;cffunction</font></strong> name=<font color="#2A00FF">&#34;init&#34;</font> hint=<font color="#2A00FF">&#34;saves Foo, and its children&#34;</font> access=<font color="#2A00FF">&#34;public&#34;</font> returntype=<font color="#2A00FF">&#34;void&#34;</font> output=<font color="#2A00FF">&#34;false&#34;</font><font color="#7F0055">&#62;</font>
    <strong><font color="#7F0055">&#60;cfargument</font></strong> name=<font color="#2A00FF">&#34;transaction&#34;</font> hint=<font color="#2A00FF">&#34;The transaction object&#34;</font> type=<font color="#2A00FF">&#34;transfer.com.sql.transaction.Transaction&#34;</font> required=<font color="#2A00FF">&#34;Yes&#34;</font><font color="#7F0055">&#62;</font>

    <strong><font color="#7F0055">&#60;cfset</font></strong> arguments.transaction.advise(<b><font color="#7F0055">this</font></b>, <font color="#2A00FF">&#34;^save&#34;</font>) <font color="#7F0055">/&#62;</font>
<strong><font color="#7F0055">&#60;/cffunction&#62;</font></strong>

<strong><font color="#7F0055">&#60;cffunction</font></strong> name=<font color="#2A00FF">&#34;saveFoo&#34;</font> hint=<font color="#2A00FF">&#34;saves Foo, and its children&#34;</font> access=<font color="#2A00FF">&#34;public&#34;</font> returntype=<font color="#2A00FF">&#34;void&#34;</font> output=<font color="#2A00FF">&#34;false&#34;</font><font color="#7F0055">&#62;</font>
    <strong><font color="#7F0055">&#60;cfargument</font></strong> name=<font color="#2A00FF">&#34;foo&#34;</font> hint=<font color="#2A00FF">&#34;The foo&#34;</font> type=<font color="#2A00FF">&#34#34;Foo&#34;</font> required=<font color="#2A00FF">&#34;Yes&#34;</font><font color="#7F0055">&#62;</font>
    <strong><font color="#7F0055">&#60;cfset</font></strong> <b><font color="#7F0055">var</font></b> children = arguments.foo.getFooChildrenArray() <font color="#7F0055">/&#62;</font>
    <strong><font color="#7F0055">&#60;cfset</font></strong> <b><font color="#7F0055">var</font></b> child = 0 <font color="#7F0055">/&#62;</font>

    <strong><font color="#7F0055">&#60;cfset</font></strong> getTransfer().save(arguments.foo) <font color="#7F0055">/&#62;</font>
    <strong><font color="#7F0055">&#60;cfloop</font></strong> array=<font color="#2A00FF">&#34;#children#&#34;</font> index=<font color="#2A00FF">&#34;child&#34;</font><font color="#7F0055">&#62;</font>
        <strong><font color="#7F0055">&#60;cfset</font></strong> getTransfer().save(child) <font color="#7F0055">/&#62;</font>
    <strong><font color="#7F0055">&#60;/cfloop&#62;</font></strong>
<strong><font color="#7F0055">&#60;/cffunction&#62;</font></strong>
</pre>

<p>And we are done.  If we ever add a method that has &#39;save&#39; at the beginning of its name, such as the saveFooParent() from before,  then it will automatically be wrapped up in a Transaction, even if the method is private.
</p>
<p>If the &#39;debug&#39; argument is set to true, the Transaction object will &#60;cftrace&#62; all the methods that are advised, so you can see if your method is being wrapped up in a <a class="externallink" href="/web/20120330010509/http://docs.transfer-orm.com/html/transferapi/transfer/com/sql/transaction/Transaction.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/sql/transaction/Transaction.html">Transaction</a> or not.
</p>
<p><div class="cbox_messagebox_info"><p class="cbox_messagebox">AOP type of Transaction handing is best suited for Singletons, such as a Service Layer, due to the code generation that occurs.</p></div>
</p></p>


