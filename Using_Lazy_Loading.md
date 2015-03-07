<h2>Lazy Loading</h2>

<p>If the attribute of &#39;lazy&#39; is set one a &#39;manytoone&#39;, &#39;onetomany&#39; or &#39;manytomany&#39; element, the items that are stored in that composition are lazily loaded into the object.
</p>
<p>This means that when the object is first generated from the database, these records are not retrieved with the initial load.
</p>
<p>Only when a function that has been generated for the lazy composite element, such as &#39;get*Array()&#39; or &#39;contains*()&#39;, is called that the required information is retrieved from the database, and the resulting object(s) are loaded.
</p>
<p>For example:
</p>
<p /><pre class="code">
<b><font color="#7F0055">&#60;object</font></b> name=<font color="#2A00FF">&#34;Foo&#34;</font><font color="#7F0055">&#62;</font>
	<b><font color="#7F0055">&#60;id</font></b> name=<font color="#2A00FF">&#34;idbasic&#34;</font> type=<font color="#2A00FF">&#34;numeric&#34;</font><font color="#7F0055">/&#62;</font>
	<b><font color="#7F0055">&#60;property</font></b> name=<font color="#2A00FF">&#34;bar&#34;</font> <font color="#7F0055">/&#62;</font>
	<b><font color="#7F0055">&#60;onetomany</font></b> name=<font color="#2A00FF">&#34;child&#34;</font> lazy=<font color="#2A00FF">&#34;true&#34;</font><font color="#7F0055">&#62;</font>
		<b><font color="#7F0055">&#60;link</font></b> to=<font color="#2A00FF">&#34;Bar&#34;</font> column=<font color="#2A00FF">&#34;FKBarID&#34;</font><font color="#7F0055">/&#62;</font>
		<b><font color="#7F0055">&#60;collection</font></b> type=<font color="#2A00FF">&#34;array&#34;</font><font color="#7F0055">&#62;</font>
		<b><font color="#7F0055">&#60;/collection&#62;</font></b>
	<b><font color="#7F0055">&#60;/onetomany&#62;</font></b>
<b><font color="#7F0055">&#60;/object&#62;</font></b>
</pre>

<p>It should be noted that the entire collection is loaded when requested, not just the singular object requested.  If you are looking at more granular control over loading, you may wish to look at <a href="wiki/Using_TransferObject_Proxies.cfm" id="w">Using TransferObject Proxies</a>
</p>
<p>
</p></p>


