<h2>Primary Key Management</h2>

<p>Transfer has several ways of handling primary keys:
</p>
<a id="Database_specific" name="Database_specific"></a><h3>Database specific</h3>

<a id="Microsoft_SQL_Server" name="Microsoft_SQL_Server"></a><h4>Microsoft SQL Server</h4>

<p>Retrieve the last created Identity value for the table, e.g.
</p>
<p><code /></p>
<pre>
&#60;id name=&#34;userid&#34; type=&#34;numeric&#34; /&#62;
</pre>

<a id="mySQL" name="mySQL"></a><h4>mySQL</h4>

<p>Retrieve the last created auto increment value for the table, e.g.
</p>
<p><code /></p>
<pre>
&#60;id name=&#34;userid&#34; type=&#34;numeric&#34; /&#62;
</pre>
<p>
</p>
<a id="PostGreSQL" name="PostGreSQL"></a><h4>PostGreSQL</h4>

<p>Retrieve the last sequence value mapped to the table, e.g.
</p>
<p><code /></p>
<pre>
&#60;object name=&#34;User&#34; sequence=&#34;user_sequence&#34;&#62;
&#60;id name=&#34;idbasic&#34; type=&#34;numeric&#34; /&#62;
 ... 
</pre>

<a id="Oracle" name="Oracle"></a><h4>Oracle</h4>

<p>Retrieve the last sequence value mapped to the table, e.g.
</p>
<p><code /></p>
<pre>
&#60;object name=&#34;User&#34; sequence=&#34;user_sequence&#34;&#62;
&#60;id name=&#34;idbasic&#34; type=&#34;numeric&#34; /&#62;
 ...
</pre>

<a id="Generic" name="Generic"></a><h3>Generic</h3>

<p>Transfer also has the capabily to generate for you:
</p>
<a id="Numeric_Primary_Keys" name="Numeric_Primary_Keys"></a><h4>Numeric Primary Keys</h4>

<p>Transfer can generate unique numeric keys per table, by setting generate=&#39;true&#39; when the type is &#39;numeric&#39; e.g.
</p>
<p><code /></p>
<pre>
&#60;id name=&#34;userid&#34; type=&#34;numeric&#34; generate=&#34;true&#34; /&#62;
</pre>

<a id="UUID_Primary_Keys" name="UUID_Primary_Keys"></a><h4>UUID Primary Keys</h4>

<p>Transfer can generate UUID keys, by setting generate=&#39;true&#39; when the type is &#39;UUID&#39; e.g.
</p>
<p><code /></p>
<pre>
&#60;id name=&#34;userid&#34; type=&#34;UUID&#34; generate=&#34;true&#34; /&#62;
</pre>

<a id="GUID_Primary_Keys" name="GUID_Primary_Keys"></a><h4>GUID Primary Keys</h4>

<p>Transfer can generate GUID keys, by setting generate=&#39;true&#39; when the type is &#39;GUID&#39; e.g.
</p>
<p><code /></p>
<pre>
&#60;id name=&#34;userid&#34; type=&#34;GUID&#34; generate=&#34;true&#34; /&#62;
</pre>

<a id="Manual" name="Manual"></a><h3>Manual</h3>

<p>Lastly, this can all be manually overwritten simply by setting the primary key value via the set() method prior to the TransferObject being created in the database, e.g.
</p>
<p><code /></p>
<pre>
user = getTransfer().new(&#34;User&#34;);&#60;br /&#62; user.setUserID(1);
getTransfer().save(user); 
</pre>

<p>This will attempt to insert the User record into the database with a ID of &#39;1&#39;.
</p>
<p /></p>


