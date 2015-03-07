<h2>Using Composite Keys</h2>

<a id="Usage" name="Usage"></a><h3>Usage</h3>

<p>The composite key specification is used when you are using composite keys within your database, and need to specify to Transfer what the unique identifier is for each object.
</p>
<p>Normally this would be done by the &#60;id&#62; element, however, this may not be possible due to the use of composite keys.
</p>
<a id="Configuration" name="Configuration"></a><h3>Configuration</h3>

<p>The XML configuration for composite keys uses a <i>&#60;compositeid&#62;</i> element to replace the usual <i>&#60;id&#62;</i>element
</p>
<p>This looks like:
</p><pre class="code">
<b><font color="#7F0055">&#60;compositeid&#62;</font></b>
   <b><font color="#7F0055">&#60;property</font></b> name=<font color="#2A00FF">&#34;propertyName&#34;</font> <font color="#7F0055">/&#62;</font>
   <b><font color="#7F0055">&#60;manytoone</font></b> name=<font color="#2A00FF">&#34;manytooneName&#34;</font> <font color="#7F0055">/&#62;</font>
   <b><font color="#7F0055">&#60;parentonetomany</font></b> class=<font color="#2A00FF">&#34;classOfParentOneToMany&#34;</font> <font color="#7F0055">/&#62;</font>
<b><font color="#7F0055">&#60;/compositeid&#62;</font></b>
</pre>

<p>Where -
</p>

<ul>
<li>The <i>name</i> attribute of the <i>property</i> element matches the <i>name</i> element of a configured <i>property</i> element within the <i>object</i>
</li>
<li>The <i>name</i> attribute of the <i>manytone</i> element matches the <i>name </i>element of a configured <i>manytone</i> element within the <i>object</i>
</li>
<li>The <i>class</i> attribute found on the <i>parentonetomany</i> is the class name of a <i>object</i> that has a <i>onetomany</i> composite element that points to the current <i>object</i> configuration.
</li></ul>

<p>Any number of these elements inside <i>compositeid</i> can be used more than once, or not all, to build the unique identifier for this <i>object</i>, based on it&#39;s wide columns and foreign key values.
</p>
<p>Which one you use will depend on your object model configuration.
</p>
<a id="Object_Retrieval" name="Object_Retrieval"></a><h3>Object Retrieval</h3>

<p>It is expected that the majority of composite id object retrieval is done via foreign key relationships, however to retrieve a specific object, the following extension to the &#39;get&#39; method is available.
</p>
<p><code>getTransfer().get()</code> allows either Strings, or Structs through the <i>key</i> argument, depending on if the ID is composite or not.
</p>
<p>When the type of ID for the object is an element of type &#60;compositeid&#62; <i>key</i> argument will require a Struct with key-value pairs.
</p>
<p>For either <i>property</i> or <i>manytoone</i> composite ID elements, the <i>name</i> attibute is used as the key in the struct, and the property or foreign key value is provided as the value respectively. 
</p>
<p>For a <i>parentonetomany</i> composite id element, the key will be &#39;parent&#39; + the Object name of the class that is specified. (For example, if you have a class of &#39;user.User&#39;, the Object name would be &#39;User&#39;), and the value is the foreign key that maps to this composite element on the object. 
</p>
<p>Again this may be confusing, but it mimics how it works on the TransferObject, which means you won&#39;t get clashes between <i>property </i>names and <i>Object</i> names in the Struct.
</p>
<p>If a key is not present within the Struct provided to compositeID, the value NULL will be used when querying for the Object.
</p>
<a id="Object_Method_Generation" name="Object_Method_Generation"></a><h3>Object Method Generation</h3>

<p>TransferObjects with a <i>compositeid</i> element have the method &#39;getCompositeID()&#39; which will return a pipe (|) delimited string containing all the values of the composite IDs configured against the object. If no value is present, an empty string will be returned for that specific value.
</p>
<a id="Example" name="Example"></a><h3>Example</h3>

<p>Taken from the tPetmarket sample application (see <a href="wiki/Example_Code.cfm" id="w">Example Code</a>).
</p>
<p /><pre class="code">
<b><font color="#7F0055">&#60;object</font></b> name=<font color="#2A00FF">&#34;ShoppingCartItem&#34;</font> table=<font color="#2A00FF">&#34;user_shoppingCart&#34;</font> decorator=<font color="#2A00FF">&#34;petmarket.com.user.ShoppingCartItem&#34;</font><font color="#7F0055">&#62;</font>
	<font color="#3F7F5F">&#60;-- &#60;use a composite key comprised of User,Item,created.  Including the date
		prevents an issue with a user purchasing the same item more than once.--&#62;</font>
	<b><font color="#7F0055">&#60;compositeid&#62;</font></b>
		<b><font color="#7F0055">&#60;manytoone</font></b> name=<font color="#2A00FF">&#34;User&#34;</font> <font color="#7F0055">/&#62;</font>
		<b><font color="#7F0055">&#60;manytoone</font></b> name=<font color="#2A00FF">&#34;Item&#34;</font> <font color="#7F0055">/&#62;</font>
		<b><font color="#7F0055">&#60;property</font></b> name=<font color="#2A00FF">&#34;created&#34;</font> <font color="#7F0055">/&#62;</font>
	<b><font color="#7F0055">&#60;/compositeid&#62;</font></b>
	<b><font color="#7F0055">&#60;manytoone</font></b> name=<font color="#2A00FF">&#34;User&#34;</font><font color="#7F0055">&#62;</font>
		<b><font color="#7F0055">&#60;link</font></b> column=<font color="#2A00FF">&#34;userid&#34;</font> to=<font color="#2A00FF">&#34;user.User&#34;</font><font color="#7F0055">/&#62;</font>
	<b><font color="#7F0055">&#60;/manytoone&#62;</font></b>
	<b><font color="#7F0055">&#60;manytoone</font></b> name=<font color="#2A00FF">&#34;Item&#34;</font><font color="#7F0055">&#62;</font>
	        <b><font color="#7F0055">&#60;link</font></b> column=<font color="#2A00FF">&#34;itemoid&#34;</font> to=<font color="#2A00FF">&#34;pets.Item&#34;</font><font color="#7F0055">/&#62;</font>
	<b><font color="#7F0055">&#60;/manytoone&#62;</font></b>
	<b><font color="#7F0055">&#60;property</font></b> name=<font color="#2A00FF">&#34;created&#34;</font> type=<font color="#2A00FF">&#34;date&#34;</font> column=<font color="#2A00FF">&#34;dateCreated&#34;</font><font color="#7F0055">/&#62;</font>
	<b><font color="#7F0055">&#60;property</font></b> name=<font color="#2A00FF">&#34;quantity&#34;</font> type=<font color="#2A00FF">&#34;numeric&#34;</font><font color="#7F0055">/&#62;</font>
<b><font color="#7F0055">&#60;/object&#62;</font></b>
</pre>

<p /></p>


