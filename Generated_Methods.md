<h2>Generated Methods</h2>

<p>These are the methods that are available for a given TransferObject, depending on its configuration.
</p>
<a id="Notation" name="Notation"></a><h3>Notation</h3>

<p>The following notation is used in this document.
</p>

<div style="page-break-inside:	avoid;">
<table border="1" cellpadding="2">
<tr>
<th>Notation
</th>
<th>Description
</th></tr>
<tr>
<td><i>property</i>
</td>
<td>An item in italics denotes a XML configuration element, such as <i>id</i>, or <i>property</i>, or <i>manytoone</i>
</td></tr>
<tr>
<td><i>[@name]</i>
</td>
<td>The value of that <i>@</i> named attribute, i.e in this instance it would be the value of the &#39;name&#39; attribute.
</td></tr></table></div>
<p><br/>
For example, if I had the following in my xml:
</p><pre class="code">
<b><font color="#7F0055">&#60;property</font></b> name=<font color="#2A00FF">&#34;Foo&#34;</font> column=<font color="#2A00FF">&#34;foo&#34;</font> <font color="#7F0055">/&#62;</font>
</pre>

<p>The notation of get<i>property[@name]</i> would translate to <i>getFoo</i>, as it is the attribute value of <i>name</i>, in the <i>property</i> element which corresponds to <i>property[@name]</i>
</p>
<p><span id="default" />
</p><a id="Default_Methods" name="Default_Methods"></a><h3>Default Methods</h3>


<div style="page-break-inside:	avoid;">
<table border="1" cellpadding="2">
<tr>
<th>TransferObject
</th>
<th>Name
</th>
<th>Arguments
</th>
<th>Returns
</th></tr>
<tr>
<td rowspan="9">Object
</td>
<td>getClassName
</td>
<td>none
</td>
<td>string: The class name of the TransferObject as defined by the config file.
</td></tr>
<tr>
<td>equalsTransfer
</td>
<td>
<a class="externallink" href="/web/20120330152150/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html">transfer.com.TransferObject</a> : the TransferObject to check equality with
</td>
<td>boolean : Whether or not two TransferObjects have the same class, and the same primary key.
</td></tr>
<tr>
<td>sameTransfer
</td>
<td>
<a class="externallink" href="/web/20120330152150/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html">transfer.com.TransferObject</a> : the TransferObject to check equality with
</td>
<td>boolean : Whether or not two TransferObjects are the same object.
</td></tr>
<tr>
<td>clone
</td>
<td>none
</td>
<td>
<a class="externallink" href="/web/20120330152150/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html">transfer.com.TransferObject</a> : A deep clone of this object, that is outside of the Transfer cache.
</td></tr>
<tr>
<td>getIsDirty
</td>
<td>none
</td>
<td>boolean : Whether or not the data on this object as changed since it was last committed to the database.
</td></tr>
<tr>
<td>getIsPersisted
</td>
<td>none
</td>
<td>boolean : Whether or not this TransferObject has been committed to the database.
</td></tr>
<tr>
<td>getIsProxy
</td>
<td>none
</td>
<td>boolean: whether or not this object is a <a class="externallink" href="/web/20120330152150/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObjectProxy.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObjectProxy.html">TransferObject Proxy</a> object.
</td></tr>
<tr>
<td>getIsLoaded
</td>
<td>none
</td>
<td>boolean: whether or not the underlying object is loaded. For non-Proxy objects, this will always be true. For <a class="externallink" href="/web/20120330152150/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObjectProxy.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObjectProxy.html">TransferObject Proxies</a>, it depends on if it has been loaded.
</td></tr>
<tr>
<td>getLoadedObject
</td>
<td>none
</td>
<td><a class="externallink" href="/web/20120330152150/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html">transfer.com.TransferObject</a> : For non-Proxy objects, returns <i>this</i>.  For <a class="externallink" href="/web/20120330152150/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObjectProxy.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObjectProxy.html">TransferObject Proxies</a>, it loads the Proxied object, and returns it.
</td></tr></table></div>

<p><span id="id" />
</p><a id="ID_Element" name="ID_Element"></a><h3>ID Element</h3>


<div style="page-break-inside:	avoid;">
<table border="1" cellpadding="2">
<tr>
<th>TransferObject
</th>
<th>Name
</th>
<th>Arguments
</th>
<th>Returns
</th></tr>
<tr>
<td rowspan="10">Object
</td>
<td>set<i>id[@name]</i>
</td>
<td><i>id[@type]</i> : The id to set it to, of the type specified by the attribute &#39;type&#39;
</td>
<td>void : This will generally only be used by Transfer, however if the ID is set before the TransferObject is create()&#39;ed, it will be inserted with the set ID, overwriting any generation or retrieval of the ID.
</td></tr>
<tr>
<td>get<i>id[@name]</i>
</td>
<td>none
</td>
<td><i>id[@type]</i> : The primary key id, of the type specified by the attribute &#39;type&#39;.<br/> If the transferObject has yet to inserted into the database it will return the configured null value for its type.
</td></tr></table></div>

<p><span id="property" />
</p><a id="Property_Element" name="Property_Element"></a><h3>Property Element</h3>


<div style="page-break-inside:	avoid;">
<table border="1" cellpadding="2">
<tr>
<th>TransferObject
</th>
<th>Name
</th>
<th>Arguments
</th>
<th>Returns
</th></tr>
<tr>
<td rowspan="4">Object
</td>
<td>set<i>property[@name]</i><br/> (If <i>property[@set]</i> == &#39;true&#39;)
</td>
<td><i>property[@type]</i> : The id to set it to, of the type specified by the attribute &#39;type&#39;
</td>
<td>void
</td></tr>
<tr>
<td>get<i>property[@name]</i><br/> (If <i>property[@get]</i> == &#39;true&#39;)
</td>
<td>none
</td>
<td><i>property[@type]</i> : The property to set, of the type specified by the attribute &#39;type&#39;.
</td></tr>
<tr>
<td>get<i>property[@name]</i>IsNull<br/> (If <i>property[@nullable]</i> == &#39;true&#39;)
</td>
<td>none
</td>
<td>boolean : if the property set is equal to the null value specified in configuration.
</td></tr>
<tr>
<td>set<i>property[@name]</i>Null<br/> (If <i>property[@nullable]</i> == &#39;true&#39;)
</td>
<td>none
</td>
<td>void : Sets the value to the configured NULL value.
</td></tr></table></div>


<p><span id="manytoone" />
</p><a id="ManyToOne_Element" name="ManyToOne_Element"></a><h3>ManyToOne Element</h3>


<div style="page-break-inside:	avoid;">
<table border="1" cellpadding="2">
<tr>
<th>TransferObject
</th>
<th>Name

</th>
<th>Arguments
</th>
<th>Returns
</th></tr>
<tr>
<td rowspan="4">Object
</td>
<td>set<i>manytoone[@name]</i>
</td>
<td>
<a class="externallink" href="/web/20120330152150/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html">transfer.com.TransferObject</a> : A TransferObject of the class defined in the <i>link[@to]</i> child element.
</td>
<td>void
</td></tr>
<tr>
<td>get<i>manytoone[@name]</i>
</td>
<td>none
</td>
<td>
<a class="externallink" href="/web/20120330152150/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html">transfer.com.TransferObject</a> : The TransferObject that is currently set.
</td></tr>
<tr>
<td>remove<i>manytoone[@name]</i>
</td>
<td>none
</td>
<td>void : Removes the set ManyToOne Child. This will cause Transfer to use NULL as the value for the foreign key in the database.
</td></tr>
<tr>
<td>has<i>manytoone[@name]</i>
</td>
<td>none
</td>
<td>boolean : Whether it as a ManyTOOne set or not
</td></tr></table></div>

<p><span id="onetomany" />
</p><a id="OneToMany_Element" name="OneToMany_Element"></a><h3>OneToMany Element</h3>


<div style="page-break-inside:	avoid;">
<table border="1" cellpadding="2">
<tr>
<th>TransferObject
</th>
<th>Name

</th>
<th>Arguments
</th>
<th>Returns
</th></tr>
<tr>
<td rowspan="8">Object
</td>
<td>get<i>onetomany[@name]</i><br/> (if <i>collection[@type]</i> == &#39;array&#39;)
</td>
<td>numeric : index of the array to get an item at.
</td>
<td>
<a class="externallink" href="/web/20120330152150/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html">transfer.com.TransferObject</a> : A TransferObject of type defined by <i>link[@to]</i>
</td></tr>
<tr>
<td>get<i>onetomany[@name]</i><br/> (if <i>collection[@type]</i> == &#39;struct&#39;)
</td>
<td>key : The unique key the TransferObject is stored under.
</td>
<td>
<a class="externallink" href="/web/20120330152150/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html">transfer.com.TransferObject</a> : A TransferObject of type defined by <i>link[@to]</i>
</td></tr>
<tr>
<td>get<i>onetomany[@name]</i>Array <br/> (if <i>collection[@type]</i> == &#39;array&#39;)
</td>
<td>none
</td>
<td>array : a shallow copy of the array of child TransferObjects.
</td></tr>
<tr>
<td>get<i>onetomany[@name]</i>Struct <br/> (if <i>collection[@type]</i> == &#39;struct&#39;)
</td>
<td>none
</td>
<td>struct : a shallow copy of the struct of child TransferObjects.
</td></tr>
<tr>
<td>get<i>onetomany[@name]</i>Iterator
</td>
<td>none
</td>
<td>
<a class="externallink" href="/web/20120330152150/http://java.sun.com/j2se/1.4.2/docs/api/java/util/Iterator.html" rel="nofollow" title="http://java.sun.com/j2se/1.4.2/docs/api/java/util/Iterator.html">java.util.Iterator</a> : creates a Iterator on a shallow copy of the collection. If <i>collection[@type]</i> == &#39;array&#39; then the items will be sorted by the specified order, if it has one.
</td></tr>
<tr>
<td>sort<i>onetomany[@name]</i><br/> (if <i>collection[@type]</i> == &#39;array&#39;)
</td>
<td>none
</td>
<td>void : Performs a software sort on the collection. Usually used after multiple setParent<i>object[@name]</i>() statements.
</td></tr>
<tr>
<td>contains<i>onetomany[@name]</i>
</td>
<td>
<a class="externallink" href="/web/20120330152150/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html">transfer.com.TransferObject</a> : A TransferObject of type defined by <i>link[@to]</i>
</td>
<td>boolean : whether or not the collection contains this object.
</td></tr>
<tr>
<td>find<i>onetomany[@name]</i>
</td>
<td>
<a class="externallink" href="/web/20120330152150/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html">transfer.com.TransferObject</a> : A TransferObject of type defined by <i>link[@to]</i>
</td>
<td>(if <i>collection[@type]</i> == &#39;array&#39;)<br/> numeric : The index of the object in the array <br/> (if <i>collection[@type]</i> == &#39;struct&#39;)<br/> string : the key the object is stored under.
</td></tr>
<tr>
<td rowspan="4">Child
</td>
<td>setParent<i>object[@name]</i>
</td>
<td>
<a class="externallink" href="/web/20120330152150/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html">transfer.com.TransferObject</a> : TransferObject of the type of the Object.
</td>
<td>void : This will add the Child to the Parent.
</td></tr>
<tr>
<td>getParent<i>object[@name]</i>
</td>
<td>none
</td>
<td>
<a class="externallink" href="/web/20120330152150/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html">transfer.com.TransferObject</a> : The TransferObject that is the parent.
</td></tr>
<tr>
<td>removeParent<i>object[@name]</i>
</td>
<td>none
</td>
<td>void : Sets the object to having no parent, and removes the Child from the Parent. This will cause Transfer to use NULL as the value for the foreign key in the database.
</td></tr>
<tr>
<td>hasParent<i>object[@name]</i>
</td>
<td>none
</td>
<td>boolean : If this TransferObject has a parent or not
</td></tr></table></div>

<p><span id="manytomany" />
</p><a id="ManyToManyElement" name="ManyToManyElement"></a><h3>ManyToManyElement</h3>


<div style="page-break-inside:	avoid;">
<table border="1" cellpadding="2">
<tr>
<th>TransferObject
</th>
<th>Name
</th>
<th>Arguments
</th>
<th>Returns
</th></tr>
<tr>
<td rowspan="11">Object
</td>
<td>add<i>manytomany[@name]</i>
</td>
<td>
<a class="externallink" href="/web/20120330152150/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html">transfer.com.TransferObject</a> : The TransferObject of type defined by <i>link[@to]</i> to add to the collection
</td>
<td>void
</td></tr>
<tr>
<td>get<i>manytomany[@name]</i><br/> (if <i>collection[@type]</i> == &#39;array&#39;)
</td>
<td>numeric : index of the array to get an item at.
</td>
<td>
<a class="externallink" href="/web/20120330152150/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html">transfer.com.TransferObject</a> : A TransferObject of type defined by <i>link[@to]</i>
</td></tr>
<tr>
<td>get<i>manytomany[@name]</i><br/> (if <i>collection[@type]</i> == &#39;struct&#39;)
</td>
<td>key : The unique key the TransferObject is stored under.
</td>
<td>
<a class="externallink" href="/web/20120330152150/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html">transfer.com.TransferObject</a> : A TransferObject of type defined by <i>link[@to]</i>
</td></tr>
<tr>
<td>remove<i>manytomany[@name]</i>
</td>
<td>
<a class="externallink" href="/web/20120330152150/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html">transfer.com.TransferObject</a> : A TransferObject of type defined by <i>link[@to]</i> to be removed from the collection.
</td>
<td>void
</td></tr>
<tr>
<td>clear<i>manytomany[@name]</i>
</td>
<td>none
</td>
<td>void : Removes all children from the collection.
</td></tr>
<tr>
<td>sort<i>manytomany[@name]</i><br/> (if <i>collection[@type]</i> == &#39;array&#39;)
</td>
<td>none
</td>
<td>void : Performs a software sort on the collection. Usually used after multiple add<i>collection@name</i> statements.
</td></tr>
<tr>
<td>get<i>manytomany[@name]</i>Array <br/> (if <i>collection[@type]</i> == &#39;array&#39;)
</td>
<td>none
</td>
<td>array : a shallow copy of the array of child TransferObjects.
</td></tr>
<tr>
<td>get<i>manytomany[@name]</i>Struct <br/> (if <i>collection[@type]</i> == &#39;struct&#39;)
</td>
<td>none
</td>
<td>struct : a shallow copy of the struct of child TransferObjects.
</td></tr>
<tr>
<td>get<i>manytomany[@name]</i>Iterator
</td>
<td>none
</td>
<td>
<a class="externallink" href="/web/20120330152150/http://java.sun.com/j2se/1.4.2/docs/api/java/util/Iterator.html" rel="nofollow" title="http://java.sun.com/j2se/1.4.2/docs/api/java/util/Iterator.html">java.util.Iterator</a> : creates a Iterator on a shallow copy of the collection. If <i>collection[@type]</i> == &#39;array&#39; then the items will be sorted by the specified order, if it has one.
</td></tr>
<tr>
<td>contains<i>manytomany[[@name]]</i>
</td>
<td>
<a class="externallink" href="/web/20120330152150/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html">transfer.com.TransferObject</a> : A TransferObject of type defined by <i>link[@to]</i>
</td>
<td>boolean : whether or not the collection contains this object.
</td></tr>
<tr>
<td>find<i>manytomany[@name]</i>
</td>
<td>
<a class="externallink" href="/web/20120330152150/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html">transfer.com.TransferObject</a> : A TransferObject of type defined by <i>link[@to]</i>
</td>
<td>(if <i>collection[@type]</i> == &#39;array&#39;)<br/> numeric : The index of the object in the array <br/> (if <i>collection[@type]</i> == &#39;struct&#39;)<br/> string : the key the object is stored under.
</td></tr></table></div></p>

