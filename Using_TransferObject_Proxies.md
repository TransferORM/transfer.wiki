<h2>Using TransferObject Proxies</h2>

<p>This attribute is found on <i>onetomany</i>, <i>manytoone</i> and <i>manytomany</i> elements, and tells Transfer to load up a collection of objects as Object Proxies, rather than the actual TransferObjects.
</p>
<p>TransferObject Proxies use onMissingMethod to proxy method calls from themselves to whatever object it is they are proxying, which is why it is a 8.0.1 only feature.
</p>
<p>Example configuration:
</p>
<p /><pre class="code">
<b><font color="#7F0055">&#60;object</font></b> name=<font color="#2A00FF">&#34;Foo&#34;</font><font color="#7F0055">&#62;</font>
	<b><font color="#7F0055">&#60;id</font></b> name=<font color="#2A00FF">&#34;idbasic&#34;</font> type=<font color="#2A00FF">&#34;numeric&#34;</font><font color="#7F0055">/&#62;</font>
	<b><font color="#7F0055">&#60;property</font></b> name=<font color="#2A00FF">&#34;bar&#34;</font> <font color="#7F0055">/&#62;</font>
	<b><font color="#7F0055">&#60;onetomany</font></b> name=<font color="#2A00FF">&#34;Child&#34;</font> proxied=<font color="#2A00FF">&#34;true&#34;</font><font color="#7F0055">&#62;</font>
		<b><font color="#7F0055">&#60;link</font></b> to=<font color="#2A00FF">&#34;Bar&#34;</font> column=<font color="#2A00FF">&#34;FKBarID&#34;</font><font color="#7F0055">/&#62;</font>
		<b><font color="#7F0055">&#60;collection</font></b> type=<font color="#2A00FF">&#34;array&#34;</font><font color="#7F0055">&#62;</font>
		<b><font color="#7F0055">&#60;/collection&#62;</font></b>
	<b><font color="#7F0055">&#60;/onetomany&#62;</font></b>
<b><font color="#7F0055">&#60;/object&#62;</font></b>
</pre>

<a id="Example_Scenario" name="Example_Scenario"></a><h3>Example Scenario</h3>

<p>For  example - you have a onetomany, say of Users-o2m-&#62;Orders.
</p>
<p>Normally this would be a pretty bad thing, as users keep making orders, and they could start ranging into the hundreds of orders, and then you have to create and populate 400 objects when the you want to get the User.
</p>
<p>So first level, is obviously, lazy loading.  So we can configure that collection to be lazy loaded, in which case, we can request the User, and the 400 Orders, don&#39;t get loaded.
</p>
<p>BUT when we do request the Orders, all 400 objects get loaded at once, which brings the server to its knees.
</p>
<p>Now we have a second level, we can write:
</p>
<p /><pre class="code">
<b><font color="#7F0055">&#60;onetomany</font></b> lazy=<font color="#2A00FF">&#34;true&#34;</font> proxied=<font color="#2A00FF">&#34;true&#34;</font><font color="#7F0055">&#62;</font>
...
<b><font color="#7F0055">&#60;onetomany&#62;</font></b>
</pre>

<p>Now, instead of querying for all the data of the 400 objects, it just queries for the IDs of the Orders, and then creates a TransferObjectProxy for each record it finds.
</p>
<p>Only when a method is called on the Proxy that requires data it doesn&#39;t know about is called on it, will it load up the TranferObject it represents.
</p>
<p>This means you could do something like:
</p>
<p /><pre class="code">
foo = transfer.get(<font color="#2A00FF">&#34;Foo&#34;</font>, 1);
len = ArrayLen(foo.getChildArray());
</pre>

<p>And there would be no loading of the underlying TransferObjects.  You could also use find() or contains(), without worrying about the objects being loaded.
</p>
<p>This should be a huge performance boost for many applications.
</p>
<p>Now that all being said, lazy, and proxied can be used separately, or together, totally at your discretion. 
</p>
<a id="Safe_Methods" name="Safe_Methods"></a><h3>Safe Methods</h3>

<p>Now, there are several things the TOP (TransferObjectProxy) knows about, and therefore won&#39;t load the underlying object when requested:
</p>

<ul>
<li>getIsPersisted() - it knows it&#39;s true, so unless it&#39;s loaded, it will return &#39;true&#39; without loading.
</li>
<li>getIsDirty() - it knows this is false, so unless it&#39;s loaded, it will return &#39;false&#39; without loading.
</li>
<li>getClassName() - it knows what class it represents, so it won&#39;t be loaded if this is called.
</li>
<li>get<i>id[@name]</i>() - the TOP stores the primary key value, so it knows about it, so it won&#39;t be loaded.
</li>
<li>with the combination of this, and the above, you can call equalsTransfer() without worrying about loading
</li></ul>

<p>Finally, the TOP knows about any properties that are used on it either as a struct key, or as a ordering property, so if the TOP is used in a collection that is order by &#39;Foo&#39;, calling getFoo() on the TOP will not cause a load, as it already has that information.
</p>
<a id="Useful_Methods" name="Useful_Methods"></a><h3>Useful Methods</h3>

<a id="getIsLoaded()" name="getIsLoaded()"></a><h4>getIsLoaded()</h4>
<p>(<a class="externallink" href="/web/20120330153358/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObjectProxy.html#getIsLoaded()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObjectProxy.html#getIsLoaded()">API</a>)
</p>
<p>This method returns whether or not the Proxied object has been loaded.  This can be useful for avoiding unnecessary TransferObject loads inside a Proxy.
</p>
<p>This method can also be found on general <a class="externallink" href="/web/20120330153358/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html#getIsLoaded()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html#getIsLoaded()">TransferObjects</a>.
</p>
<a id="getLoadedObject()" name="getLoadedObject()"></a><h4>getLoadedObject()</h4>

<p>(<a class="externallink" href="/web/20120330153358/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObjectProxy.html#getLoadedObject()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObjectProxy.html#getLoadedObject()">API</a>)
</p>
<p>This returns the Proxied object, and forces a load of the object if it not yet loaded.
</p>
<p>This is particularly useful if you are doing metadata based operations on TransferObjects.  Since the proxy doesn&#39;t have any of the methods that exist on the proxied object, due to the use of onMissingMethod, this makes it very hard.  By having access to the Proxied object directly via getLoadedObject(), it makes these sort of operations possible.
</p>
<p>This method can also be found on general <a class="externallink" href="/web/20120330153358/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html#getLoadedObject()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html#getLoadedObject()">TransferObjects</a>.
</p>
<a id="getIsProxy()" name="getIsProxy()"></a><h4>getIsProxy()</h4>
<p>(<a class="externallink" href="/web/20120330153358/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObjectProxy.html#getIsProxy()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObjectProxy.html#getIsProxy()">API</a>)
</p>
<p>This method returns whether or not the given object is a Proxy.  This can be useful in determining at runtime if a given object is a proxy, as it may, or may not be, depending on whether it was loaded through a collection, or directly.
</p>
<p>This method can also be found on general <a class="externallink" href="/web/20120330153358/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html#getIsProxy()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html#getIsProxy()">TransferObjects</a>.
</p>
<a id="Caveats" name="Caveats"></a><h3>Caveats</h3>

<p>It should be noted that the Proxy will proxy both the generated TransferObject and the Decorator.
</p>
<p>So, if you are just using a TransferObject, the structure is:
</p>
<p>TransferObjectProxy -loads-&#62;TransferObject
</p>
<p>If you are using a Decorator:
</p>
<p>TransferObjectProxy -loads-&#62;Decorator -contains-&#62;TransferObject
</p>
<p>This means that when you are proxying objects, the type of the CFC won&#39;t always be the type as found in the decorator, it can end up being <code>transfer.com.TransferObjectProxy</code>.
</p>
<p>Therefore, you may wish to set your argument and return types to <code>transfer.com.TransferObject</code> or <code>any</code> for object&#39;s that are being proxied.
</p>
<p><div class="cbox_messagebox_warning"><p class="cbox_messagebox">Do realise that CFC creation and population does have its expense, so if you are creating 1,000,000 TransferObjectProxies, it may well be slow.  So still load test, and make sure that your application performs well, etc. There is no silver bullet ;o) </p></div>
</p>
<p>
</p></p>

