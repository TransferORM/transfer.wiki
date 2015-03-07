<h2>Retrieving Query Lists</h2>

<p>There are several ways in which to retrieve Queries from Transfer, where sometimes getting an object is not appropriate.
</p>
<p>This can be particularly true when needing to retrieve a large number of values, and performance is a concern.
</p>
<p>All &#39;list*()&#39; functions, except &#39;listByQuery()&#39; will not retrieve relationships, due to performance concerns.  If you are looking to retrieve data with/by a relationship, use <a href="wiki/Retrieving_Query_Lists.cfm#Transfer.listByQuery(query)" id="w">listByQuery()</a>
</p>
<a id="Transfer.list(class%2C_%5BorderProperty%5D%2C_%5BorderASC%5D%2C_%5BuseAliases%5D)" name="Transfer.list(class%2C_%5BorderProperty%5D%2C_%5BorderASC%5D%2C_%5BuseAliases%5D)"></a><h3>Transfer.list(class, [orderProperty], [orderASC], [useAliases])</h3>
<p>(<a class="externallink" href="/web/20120428170850/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#list()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#list()">API</a>)
</p>
<p>Queries the database for all the records of a given class in the database and returns them
</p>
<p>Column names are aliased to the property names set in the configuration file, unless otherwise specified by setting &#39;useAliases=false&#39;.
</p>
<p /><pre class="code">
qCategories = transfer.list(<font color="#2A00FF">&#34;system.Category&#34;</font>, <font color="#2A00FF">&#34;orderIndex&#34;</font>);

<font color="#3F7F5F">&#60;---  The variable qCategories will be a query of all categories.  The records will be in ascending order based on the orderIndex property. ---!&#62;
</font></pre>

<a id="Transfer.listByProperty(class%2C_property%2C_value%2C_%5BorderProperty%5D%2C_%5BorderASC%5D%2C_%5BuseAliases%5D)" name="Transfer.listByProperty(class%2C_property%2C_value%2C_%5BorderProperty%5D%2C_%5BorderASC%5D%2C_%5BuseAliases%5D)"></a><h3>Transfer.listByProperty(class, property, value, [orderProperty], [orderASC], [useAliases])</h3>
<p>(<a class="externallink" href="/web/20120428170850/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#listByProperty()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#listByProperty()">API</a>)
</p>
<p>Queries the database for all the records of a given class in the database, filtered by a property of the class, and returns them.
</p>
<p>Column names are aliased to the property names set in the configuration file, unless otherwise specified by setting &#39;useAliases=false&#39;.
</p>
<p /><pre class="code">
qAddresses = transfer.listByProperty(<font color="#2A00FF">&#34;user.address&#34;</font>, <font color="#2A00FF">&#34;state&#34;</font>, <font color="#2A00FF">&#34;NY&#34;</font>);

<font color="#3F7F5F">&#60;---  The variable qAddresses will be a query of addresses that have the value of the state property equal to NY. ---!&#62;
</font></pre>

<a id="Transfer.listByPropertyMap(class%2C_propertyMap%2C_%5BorderProperty%5D%2C_%5BorderASC%5D%2C_%5BuseAliases%5D)" name="Transfer.listByPropertyMap(class%2C_propertyMap%2C_%5BorderProperty%5D%2C_%5BorderASC%5D%2C_%5BuseAliases%5D)"></a><h3>Transfer.listByPropertyMap(class, propertyMap, [orderProperty], [orderASC], [useAliases])</h3>
<p>(<a class="externallink" href="/web/20120428170850/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#listByPropertyMap()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#listByPropertyMap()">API</a>)
</p>
<p>Queries the database for all the records of a given class in the database, filtered by a struct of values, where the struct key is the object property, and the value is the value to filter by.
</p>
<p>Column names are aliased to the property names set in the configuration file, unless otherwise specified by setting &#39;useAliases=false&#39;.
</p>
<p /><pre class="code">
map = StructNew();
StructInsert(map, <font color="#2A00FF">&#34;state&#34;</font>, <font color="#2A00FF">&#34;NY&#34;</font>);
StructInsert(map, <font color="#2A00FF">&#34;city&#34;</font>, <font color="#2A00FF">&#34;Albany&#34;</font>);
qAddresses = transfer.listByPropertyMap(<font color="#2A00FF">&#34;user.address&#34;</font>, map, <font color="#2A00FF">&#34;lastName&#34;</font>, <b><font color="#7F0055">false</font></b>);

<font color="#3F7F5F">&#60;---  The variable qAddresses will be a query of addresses that have the value of the state property equal to NY and a value of the city property equal to Albany. 
The records will be in descending order based on the lastName property. ---!&#62;
</font></pre>

<a id="Transfer.listByQuery(query)" name="Transfer.listByQuery(query)"></a><h3>Transfer.listByQuery(query)</h3>
<p>(<a class="externallink" href="/web/20120428170850/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#listByQuery()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#listByQuery()">API</a>)
</p>
<p>Queries the database and returns the results based on the TQL query that is passed to it.
</p>
<p>It should be noted that TQL Query Objects are reused after they are executed, so they will lose their state after the listByQuery() operation.
</p>
<p /><pre class="code">
query = transfer.createQuery(<font color="#2A00FF">&#34;from post.Post as Post join user.User orderBy Post.DateTime&#34;</font>);
qPosts = transfer.listByQuery(query);

<font color="#3F7F5F">&#60;---  The variable qPosts will be a query of posts with their author information.  The records will be in ascending order based on the post&#39;s dateTime property. ---!&#62;
</font></pre>

<p>For information on TQL and the TQL Query object, see <a href="wiki/Transfer_Query_Language.cfm" id="w">Transfer Query Language</a>.
</p>
<p /></p>

