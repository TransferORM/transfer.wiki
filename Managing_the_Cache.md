<h2>Managing the Cache</h2>

<p>Transfer has an in built Object Caching system that is highly configurable.
</p>
<p>This means that for every <a class="externallink" href="/web/20120505023326/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html">TransferObject</a> that is created, or retrieved via Transfer is also stored within the configured cache. This speeds up subsequent retrievals greatly as TransferObjects can be fetched from memory, and a database hit is not required.
</p>
<p>For example, if I was to write;
</p>
<p /><pre class="code">
<strong><font color="#7F0055">&#60;cfscript&#62;</font></strong>
	user = getTransfer().get(<font color="#2A00FF">&#34;user.User&#34;</font>, 1);
<strong><font color="#7F0055">&#60;/cfscript&#62;</font></strong>
</pre>

<p>The first time that this is run, Transfer will retrieve it from the database. However, the next time that Transfer is asked for user.User with the ID of &#39;1&#39;, it will fetch it from the cache.
</p>
<p>Also, if I write:
</p>
<p /><pre class="code">
<strong><font color="#7F0055">&#60;cfscript&#62;</font></strong>
 	post = getTransfer().get(<font color="#2A00FF">&#34;post.Post&#34;</font>, 1);
<strong><font color="#7F0055">&#60;/cfscript&#62;</font></strong>
</pre>

<p>And the post.Post object contains the user.User that was already retrieved above, it would fetch the User TransferObject from the cache, rather than from the database.
</p>
<p>This means that there is only ever one TransferObject for a given entity (i.e. a particular User, or a Post) stored inside the cache at any given moment.
</p>
<p>While this can create an extra degree of complexity to an application, it also allows a great deal of control over data within the system.
</p>
<a id="Memory_Management" name="Memory_Management"></a><h3>Memory Management</h3>

<p>The cache is configured such that it discards TransferObjects when the underlying Java engine requests memory to be freed.
</p>
<p>This runs separately to all other configuration options, and cannot be turned off.
</p>
<p>This is to ensure that the server&#39;s memory is not over run, and to ensure the cache doesn&#39;t become a memory leak.
</p>
<a id="Configuration" name="Configuration"></a><h3>Configuration</h3>

<p>All the aspects of Caching in Transfer is configured via the <a href="wiki/Transfer_Configuration_File.cfm#ObjectCache" id="w">Transfer Configuration File</a>
</p>
<p>By default, all TransferObjects are cached in the &#39;instance&#39; scope, and are stored indefinitely.
</p>
<a id="Caching_Types_in_Transfer" name="Caching_Types_in_Transfer"></a><h3>Caching Types in Transfer</h3>

<p>There are several different types of caching available with Transfer, each one having it&#39;s own capabilities.
</p>

<ul>
<li><b>instance</b><br/> Instance caching is the default caching for Transfer Objects. Instance caching is where the caching mechanism is stored as a proprety of the Transfer library itself, and is specific to that instance of library.
</li>
<li><b>application</b><br/> Application caching is where the caching mechanism is stored in the application scope of the ColdFusion application, under the key specified in the <a href="wiki/Transfer_Configuration_File.cfm#ObjectCache" id="w">Transfer Configuration File</a>.  <br/>This can be used to share the cache across multiple instances of Transfer within an application, as long as the configuration is the same between them.
</li>
<li><b>session</b><br/> Session caching is where the caching mechanism is stored in the session scope of the user, under the key specified in the <a href="wiki/Transfer_Configuration_File.cfm#ObjectCache" id="w">Transfer Configuration File</a>.. <br/> Sessions must be enabled for session scope caching to work. If sessions are disabled, the request scope is used.
</li>
<li><b>transaction</b><br/> Transaction caching is where the caching mechanism is stored in the session scope of the user, under the key specified in the <a href="wiki/Transfer_Configuration_File.cfm#ObjectCache" id="w">Transfer Configuration File</a>, however, when a create(), update() or save() call is made on the object, it is discarded from the cache.
</li>
<li><b>request</b><br/> Request caching is where the caching mechanism is stored in the request scope of the user, under the key specified in the <a href="wiki/Transfer_Configuration_File.cfm#ObjectCache" id="w">Transfer Configuration File</a>.
</li>
<li><b>server</b><br/> Server caching is where the caching mechanism is stored in the server scope of the ColdFusion server, under the key specified in the <a href="wiki/Transfer_Configuration_File.cfm#ObjectCache" id="w">Transfer Configuration File</a>.  <br/> This can be used to share the cache across multiple instances of Transfer within an server, as long as the configuration is the same between them.
</li>
<li><b>none</b><br/> None caching is where there is no caching.
</li></ul>

<p />
<div class="cbox_messagebox_warning">
<p class="cbox_messagebox">Setting the cache settings for objects that have composites (i.e. onetomany, manytoone, manytomany) such that they are in difference scopes could cause indeterminate behaviour.</p></div>

<p>Example:
</p><pre class="code">
<b><font color="#7F0055">&#60;transfer&#62;</font></b>
   <b><font color="#7F0055">&#60;objectCache&#62;</font></b>
      <b><font color="#7F0055">&#60;defaultcache&#62;</font></b>
         <b><font color="#7F0055">&#60;scope</font></b> type=<font color="#2A00FF">&#34;instance&#34;</font><font color="#7F0055">&#62;</font>
      <b><font color="#7F0055">&#60;/defaultcache&#62;</font></b>
      <b><font color="#7F0055">&#60;cache</font></b> class=<font color="#2A00FF">&#34;Foo&#34;</font><font color="#7F0055">&#62;</font>
         <b><font color="#7F0055">&#60;scope</font></b> type=<font color="#2A00FF">&#34;request&#34;</font><font color="#7F0055">&#62;</font>
      <b><font color="#7F0055">&#60;/cache&#62;</font></b>
   <b><font color="#7F0055">&#60;/objectCache&#62;</font></b>
   <b><font color="#7F0055">&#60;objectDefinitions&#62;</font></b>
      <b><font color="#7F0055">&#60;object</font></b> name=<font color="#2A00FF">&#34;Bar&#34;</font><font color="#7F0055">&#62;</font>
         ...
         <b><font color="#7F0055">&#60;manytoone</font></b> name=<font color="#2A00FF">&#34;Foo&#34;</font><font color="#7F0055">&#62;</font>...<b><font color="#7F0055">&#60;/manytoone&#62;</font></b>
      <b><font color="#7F0055">&#60;/object&#62;</font></b>
      <b><font color="#7F0055">&#60;/object</font></b> name=<font color="#2A00FF">&#34;Foo&#34;</font><font color="#7F0055">&#62;</font>...<b><font color="#7F0055">&#60;/object&#62;</font></b>
   <b><font color="#7F0055">&#60;/objectDefinitions&#62;</font></b>
<b><font color="#7F0055">&#60;/transfer&#62;</font></b>
</pre>

<p>This would cause indeterminate behaviour, as the <i>Bar</i> objects would retain a copy of <i>Foo</i>, as there is no way the system can track when a request has timed out and act accordingly.
</p>
<p>If this sort of set up is necessary, it may be better to have a short <i>accessedminutestimeout</i>, or <i>maxminutestimeout</i> cache setting on the Foo object, to allow for short caching periods.
</p>
<a id="Caching_methods" name="Caching_methods"></a><h3>Caching methods</h3>

<p>There are several methods that can be used with caching.
</p>
<a id="Transfer.discard(object)" name="Transfer.discard(object)"></a><h4>Transfer.discard(object)</h4>
<p>(<a class="externallink" href="/web/20120505023326/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#discard()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#discard()">API</a>)
</p>
<p>Removes an object from its designated caching mechanism.
</p>
<p>This will also discard any objects that have a reference to this object via composition.
</p>
<p>It should be noted that Transfer.save() and Transfer.update() on a discarded object will update the object currently in cache to the state of the saved object
</p>
<a id="Transfer.discardByClassAndKey(className%2C_key)" name="Transfer.discardByClassAndKey(className%2C_key)"></a><h4>Transfer.discardByClassAndKey(className, key)</h4>
<p>(<a class="externallink" href="/web/20120505023326/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#discardByClassAndKey()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#discardByClassAndKey()">API</a>)
</p>
<p>Removes an object from its designated caching mechanism by its class and its key, if it exists.
</p>
<p>It should be noted that <a class="externallink" href="/web/20120505023326/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#save()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#save()">Transfer.save()</a> and <a class="externallink" href="/web/20120505023326/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#update()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#update()">Transfer.update()</a> on a discarded object will update the object currently in cache to the state of the saved object.
</p>
<a id="Transfer.discardByClassAndKeyArray(className%2C_keyArray)" name="Transfer.discardByClassAndKeyArray(className%2C_keyArray)"></a><h4>Transfer.discardByClassAndKeyArray(className, keyArray)</h4>
<p>(<a class="externallink" href="/web/20120505023326/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#discardByClassAndKeyArray()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#discardByClassAndKeyArray()">API</a>)
</p>
<p>Removes an object from its designated caching mechanism by its class and each key in the array, if it exists.
</p>
<p>It should be noted that <a class="externallink" href="/web/20120505023326/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#save()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#save()">Transfer.save()</a> and <a class="externallink" href="/web/20120505023326/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#update()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#update()">Transfer.update()</a> on a discarded object will update the object currently in cache to the state of the saved object.
</p>
<a id="Transfer.discardByClassAndKeyQuery(className%2C_keyQuery%2C_columnName)" name="Transfer.discardByClassAndKeyQuery(className%2C_keyQuery%2C_columnName)"></a><h4>Transfer.discardByClassAndKeyQuery(className, keyQuery, columnName)</h4>
<p>(<a class="externallink" href="/web/20120505023326/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#discardByClassAndKeyQuery()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#discardByClassAndKeyQuery()">API</a>)
</p>
<p>Removes an object from its designated caching mechanism by its class and each key in the query, if it exists.
</p>
<p>It should be noted that <a class="externallink" href="/web/20120505023326/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#save()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#save()">Transfer.save()</a> and <a class="externallink" href="/web/20120505023326/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#update()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#update()">Transfer.update()</a> on a discarded object will update the object currently in cache to the state of the saved object.
</p>
<a id="Transfer.discardAll()" name="Transfer.discardAll()"></a><h4>Transfer.discardAll()</h4>
<p>(<a class="externallink" href="/web/20120505023326/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#discardAll()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#discardAll()">API</a>)
</p>
<p>Discards all objects that are currently stored in the Transfer cache.
</p>
<p>It should be noted that <a class="externallink" href="/web/20120505023326/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#save()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#save()">Transfer.save()</a> and <a class="externallink" href="/web/20120505023326/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#update()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#update()">Transfer.update()</a> on a discarded object will update the object currently in cache to the state of the saved object.
</p>
<a id="Transfer.recycle(object)" name="Transfer.recycle(object)"></a><h4>Transfer.recycle(object)</h4>
<p>(<a class="externallink" href="/web/20120505023326/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#recycle()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#recycle()">API</a>)
</p>
<p>Resets the state of the TransferObject, and puts it back into a pool of TransferObjects to be populated with data.
</p>
<p>This is very good for performance, as it means the system does not need to create a new TransferObject when requested to, it can recycle an old one.
</p>
<p>The Recycle method should only be utilised once a TransferObject has either (a) not been inserted in the database, (b) discarded from the cache or (c) deleted from the system, as the TransferObject loses all state once it has been recycled.
</p>
<p />
<div class="cbox_messagebox_info">
<p class="cbox_messagebox">Due to the performance increases provided by ColdFusion 8, recycling provides little, if no benefit on that platform.</p></div>

<p /></p>