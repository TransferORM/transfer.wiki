<h2>Using Clone()</h2>

<p>You are able to make a deep clone of every generated TransferObject, by calling &#39;clone()&#39; on it.
</p>
<p>For example:
<code /></p>
<pre>
&#60;cfscript&#62;
   user = getTransfer().get(&#34;user.User&#34;, 1);
   cloneUser = user.clone();
&#60;/cfscript&#62;
</pre>

<p>This cloned object is outside of any caching that is currently in use within Transfer, which means that any changes that are done to this object, and are not saved, are only particular to the request that they are currently in.
</p>
<p>It should be noted that <a class="externallink" href="/web/20120330151751/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#save()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#save()">Transfer.save()</a> and <a class="externallink" href="/web/20120330151751/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#update()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#update()">Transfer.update()</a> on a clone object will update the object currently in cache to the state of the saved object
</p>
<a id="Caveat_on_cloned_objects" name="Caveat_on_cloned_objects"></a><h3>Caveat on cloned objects</h3>

<p>Cloned objects should not be added as composites to objects that are not clones. This can cause indeterminate results.
</p>
<a id="Why_would_you_use_Clone%3F" name="Why_would_you_use_Clone%3F"></a><h3>Why would you use Clone?</h3>

<p>Cloning is very useful when you want to make changes to an object, but you don&#39;t want those changes reflected in the cache until you save the object back to the database.
</p>
<p>The primary example of this is in validation of an object.  Say for example, you get() a User from the database, and you are populating it with form data, you may not know if the data in the User object is valid or not, until you call User.validate(), but if you make changes to the User object that just came out of cache, it is possible that invalid data would be visible across your application.
</p>
<p>To avoid this issue, you can create a clone() of your User, by calling:
</p>
<p><code /></p>
<pre>
&#60;cfscript&#62;
   user = getTransfer().get(&#34;user.User&#34;, 1);
   cloneUser = user.clone();
&#60;/cfscript&#62;
</pre>

<p>This creates a new User which is a clone of the original.  Changes can be made to the clone quite happily, without having to worry about them being visible across your cache.  So that means you can call .validate() on the cloneUser, and check to see if the data is valid before saving it.
</p>
<p>For example:
<code /></p>
<pre>
&#60;cfscript&#62;
   user = getTransfer().get(&#34;user.User&#34;, 1);
   cloneUser = user.clone();

   cloneUser.setName(&#34;&#34;);
   isValid = cloneUser.validate();
&#60;/cfscript&#62;
</pre>

<p>When the cloneUser is saved, it&#39;s state is synchronised with the original User that came from the cache, thus ensuring that only valid data is visible across the cache.
</p>
<a id="Clone_and_lazy%3D%22true%22" name="Clone_and_lazy%3D%22true%22"></a><h3>Clone and lazy=&#34;true&#34;</h3>

<p>It should be noted that if you clone() an object, it will not automatically duplicate any relationships that are set to lazy=&#34;true&#34;.  Those are lazy loaded when requested on the clone.  In this way you can ensure how many objects are duplicated when cloning a particular object.
</p>
<p>
</p></p>
