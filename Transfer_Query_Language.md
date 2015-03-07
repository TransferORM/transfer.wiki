<h2>Transfer Query Language</h2>

<p>Transfer Query Language is another abstraction layer between the database and the Object model that the developer has created, that allows you to perform SQL like queries against the database.
</p>
<p>This has been developed so that you can leverage the knowledge you already have about your Object Oriented model to do your gateway queries, as well as being able to do queries with less code, as Transfer already knows what columns are required per table, and the relationships between objects.
</p>
<p>Transfer then takes the responsibility to translate the TQL script, combined with your Object configuration file into SQL that is then run against the database.
</p>
<a id="The_Transfer_Query_Object" name="The_Transfer_Query_Object"></a><h3>The Transfer Query Object</h3>

<p>The Transfer Query object is a CFC of type <a class="externallink" href="/web/20120317073259/http://docs.transfer-orm.com/html/transferapi/transfer/com/tql/Query.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/tql/Query.html">transfer.com.tql.Query</a> , and is used as the main holder for information about the TQL Script.
</p>
<p>To do a <a class="externallink" href="/web/20120317073259/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#listByQuery()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#listByQuery()">Transfer.listByQuery()</a> or a <a class="externallink" href="/web/20120317073259/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#readByQuery()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#readByQuery()">Transfer.readByQuery()</a> you must first create a new TQL Query object. For more information on these methods, check the <a class="externallink" href="/web/20120317073259/http://www.transfer-orm.com/transfer/documentation/database.html" rel="nofollow" title="http://www.transfer-orm.com/transfer/documentation/database.html">Database Management Methods</a> section.
</p>
<a id="Creating_a_Query_Object" name="Creating_a_Query_Object"></a><h4>Creating a Query Object</h4>

<p>To create a query object, call the <a class="externallink" href="/web/20120317073259/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#createQuery()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#createQuery()">createQuery(tql)</a> method on the <a class="externallink" href="/web/20120317073259/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html">transfer.com.Transfer</a> CFC with the required TQL Script as an argument. This will return the TQL Query object that is based on the entered TQL script.
</p>
<p>For example:
</p>
<p /><pre class="code">
query = getTransfer().createQuery(<font color="#2A00FF">&#34;from post.Post&#34;</font>);
</pre>

<p>Where &#39;query&#39; is the resultant <a class="externallink" href="/web/20120317073259/http://docs.transfer-orm.com/html/transferapi/transfer/com/tql/Query.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/tql/Query.html">transfer.com.tql.Query</a> object.
</p>
<a id="TQL_Query_Methods" name="TQL_Query_Methods"></a><h4>TQL Query Methods</h4>

<p>The TQL Query Object has a series of methods that can effect how the TQL script is resolved by Transfer:
</p>
<a id="Query.setAliasColumns(aliasColumns)" name="Query.setAliasColumns(aliasColumns)"></a><h5>Query.setAliasColumns(aliasColumns)</h5>
<p>(<a class="externallink" href="/web/20120317073259/http://docs.transfer-orm.com/html/transferapi/transfer/com/tql/Query.html#setAliasColumns()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/tql/Query.html#setAliasColumns()">API</a>)
</p>
<p>By default, database columns in the resultant query are aliased to the name of the <i>Property</i> that they are assigned in the Object configuration XML file. To turn this off, so that the query uses the original column names:
</p>
<p /><pre class="code">
query.setAliasColumns(<b><font color="#7F0055">false</font></b>);
</pre>

<p>By default, aliasing columns is set to &#39;true&#39;.
</p>
<a id="Query.setDistinctMode(distinctMode)" name="Query.setDistinctMode(distinctMode)"></a><h5>Query.setDistinctMode(distinctMode)</h5>
<p>(<a class="externallink" href="/web/20120317073259/http://docs.transfer-orm.com/html/transferapi/transfer/com/tql/Query.html#setDistinctMode()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/tql/Query.html#setDistinctMode()">API</a>)
</p>
<p>By default, the resultant SQL query from the TQL script is not a <code>SELECT DISTINCT...</code> query. Since there is no <code>DISTINCT</code> keyword in TQL, the query must be set to &#39;DistinctMode&#39; to produce the same effect. e.g.
</p>
<p /><pre class="code">
query.setDistinctMode(<b><font color="#7F0055">true</font></b>);
</pre>

<a id="Query.setParam(name%2C_%5Bvalue%5D%2C_%5Btype%5D%2C_%5Blist%5D%2C_%5BisNull%5D)%5D" name="Query.setParam(name%2C_%5Bvalue%5D%2C_%5Btype%5D%2C_%5Blist%5D%2C_%5BisNull%5D)%5D"></a><h5>Query.setParam(name, [value], [type], [list], [isNull])]</h5>
<p>(<a class="externallink" href="/web/20120317073259/http://docs.transfer-orm.com/html/transferapi/transfer/com/tql/Query.html#setParam()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/tql/Query.html#setParam()">API</a>)
</p>
<p>TQL has the ability to specify place holders for mapped paramters within the TQL by using a &#39;:&#39; in front of the mapped parameter&#39;s name. For example, the TQL:
</p>
<p><code /></p>
<pre>
from post.Post as Post where Post.name = :postName	
</pre>

<p>Has the mapped parameter &#39;postName&#39; that has to be set before the query can be run.
</p>
<p>To set the mapped parameter a value, the method Query.setParam is used. For example to set the &#39;postName&#39; mapped param to &#39;foo&#39;:
</p>
<p><code /></p>
<pre>
query.setParam(&#34;postName&#34;, &#34;foo&#34;, &#34;string&#34;); 
</pre>

<p>The type argument can be set to the same &#39;type&#39; attributes that can be found on <i>Property</i> elements in the object configuration xml file, i.e. string, numeric, boolean, date, binary, GUID, and UUID. By default, it is set to &#39;string&#39;.
</p>
<p>The &#39;list&#39; argument tells the Query object that the value being set to the mapped parameter is actually a list of values, exactly like the &#39;list&#39; attribute on <code>&#60;cfqueryparam&#62;</code>. By default this set to false.
</p>
<p>Again, exactly like <code>&#60;cfqueryparam&#62;</code>, the &#39;null&#39; argument takes a boolean that sets the value of the mapped parameter to <code>NULL</code>. By default, this is set to false.
</p>
<a id="Query.setCacheEvaluation(cacheEvaluation)" name="Query.setCacheEvaluation(cacheEvaluation)"></a><h5>Query.setCacheEvaluation(cacheEvaluation)</h5>
<p>(<a class="externallink" href="/web/20120317073259/http://docs.transfer-orm.com/html/transferapi/transfer/com/tql/Query.html#setCacheEvaluation()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/tql/Query.html#setCacheEvaluation()">API</a>)
</p>
<p>Transfer caches the SQL which is generated from your TQL query when
executing queries to increase performance. This cached evaluation is
not specific to the mapped parameter values that are used in the
query. This cache is enabled by default.
</p>
<p>When dynamically generating TQL queries that will *never* be executed
again, or executing a large number of vastly different TQL queries you
may disable the evaluation cache to save memory.
</p>
<p>In general you should not modify this setting.
</p>
<p>To disable the cache call:
</p>
<p /><pre class="code">
query.setCacheEvaluation(<b><font color="#7F0055">false</font></b>);
</pre>

<p>By default evaluation caching is set to true.
</p>
<p><div class="cbox_messagebox_warning"><p class="cbox_messagebox">Prior to version 1.1 of Transfer, the default setting for cache evaluation is &#39;false&#39;, not &#39;true&#39;</p></div>
</p>
<a id="TQL_Custom_Tags" name="TQL_Custom_Tags"></a><h3>TQL Custom Tags</h3>

<p>If you don&#39;t wish to use the TQL Query Object, you can also use the <a href="wiki/TQL_Custom_Tags.cfm" id="w">TQL Custom Tags</a> that are also available, and provides the same functionality with a different style of syntax.
</p>
<a id="Transfer_Query_Language_Syntax" name="Transfer_Query_Language_Syntax"></a><h3>Transfer Query Language Syntax</h3>

<p>The Transfer Query Language is its own scripting language that was written in Java and ColdFusion. The following is the syntax that is allowed when using TQL.
</p>
<p>Legend [ x ] - &#39;x&#39; can appear 0 or 1 times <br/> [ x ]* - &#39;x&#39; can appear 0 to infinity times. <br/> ( x ) - &#39;x&#39; must appear <br/> x | y - &#39;x&#39; or &#39;y&#39; <br/> &#34;(&#34; - a real ( <br/> ... - and so on...
</p>
<a id="Identifiers" name="Identifiers"></a><h4>Identifiers</h4>


<ul>
<li><i>class</i> - A class name as defined in the Transer Object Configuration file, i.e. &#39;post.Post&#39; or &#39;system.Category&#39;
</li>
<li><i>property</i> - The name of a property on the class that it is associated with. i.e. &#39;post.Post.Name&#39; &#39;Name&#39; would be the property &#39;Name&#39; on &#39;post.Post&#39;.
</li>
<li><i>columnAlias</i> - The name you wish the column, i.e. the <i>property</i> to be in the resultant query. Can be of the pattern [ a-z | A-Z ][ a-z | A-Z | 0-9 | _ ]* for Example: &#39;post.Post.name as postName&#39;, where &#39;postName&#39; is the columnAlias.
</li>
<li><i>classAlias</i> - The shorthand version of the <i>class</i> you wish this to be in the query. Can be of the pattern [ a-z | A-Z ][ a-z | A-Z | 0-9 | _ ]*. For example: &#39;post.Post as Post&#39;, where &#39;Post&#39; is the classAlias.
</li>
<li><i>mappedParameter</i> - An identifier of pattern :[ a-z | A-Z | 0-9 | _ ]*, that is set in the TQL Query object before being evaluated. For example: &#39;from post.Post where post.Post.name = :name&#39; where &#39;:name&#39; is a mappedParameter.
</li>
<li><i>subSelectStatement</i> - A sub-select TQL statement. Must start with a &#39;select...&#39;. For example: &#39;from post.Post as Post where post.Name IN (select User.name from user.User as User)&#39; where &#39;select User.name from user.User as User&#39; is a subSelectStatement.
</li></ul>

<a id="Basic_List_Queries" name="Basic_List_Queries"></a><h4>Basic List Queries</h4>

<p><code>from <i>class</i></code>
</p>
<p>This produces a query that selects all the columns that defined in the <i>class</i>es object definitions that are present in the &#39;from&#39; statement.
</p>
<p>For Example: <code>from post.Post</code> will return all the columns as defined from the &#39;post.Post&#39; object, from the table that &#39;post.Post&#39; is configured to.
</p>
<p><code>select * from <i>class</i></code>
</p>
<p>This code, produces exactly the same result as above. The &#39;*&#39; operator tells Transfer to resolve all properties of the given <i>class</i>es in the &#39;from&#39; statement.
</p>
<p>For example: <code>from post.Post</code> is exactly the same as <code>select * from post.Post</code>
</p>
<a id="Selecting_specific_columns" name="Selecting_specific_columns"></a><h4>Selecting specific columns</h4>

<p><code>select <i>class</i>.<i>property</i> [, <i>class</i>.<i>property</i>]* from <i>class</i></code>
</p>
<p>To select specific properties from a query, you can specify them much like you would columns in a regular SQL expression.
</p>
<p>For example: <code>select post.Post.postName, post.Post.postDate from post.Post</code> will select the &#39;postName&#39; and the &#39;postDate&#39; properties from the table that represents &#39;post.Post&#39;.
</p>
<a id="Aliasing_column_names" name="Aliasing_column_names"></a><h4>Aliasing column names</h4>

<p><code> select <i>class</i>.<i>property</i> [as <i>columnAlias</i>] from <i>class</i> </code>
</p>
<p>It is also possible to manually alias columns to specific names.
</p>
<p>For example: <code>select post.Post.name as title from post.Post</code> where &#39;title&#39; is the alias, will alias the property &#39;postName&#39; to &#39;title&#39; in the query resultset.
</p>
<a id="Aliasing_columns_names%2C_while_also_selecting_all" name="Aliasing_columns_names%2C_while_also_selecting_all"></a><h4>Aliasing columns names, while also selecting all</h4>

<p><code> select <i>class</i>.<i>property</i> [as <i>columnAlias</i>] [, <i>class</i>.<i>property</i> [as <i>columnAlias</i>] | * ]* from <i>class</i> </code>
</p>
<p>Often you will only want to alias some columns in a TQL query, but still automatically select the rest. By including the &#39;* operator into the &#39;select&#39; part of the TQL script, this tells Transfer to include all properties into the query result.
</p>
<p>For example, to select the &#39;name&#39; property of &#39;post.Post&#39; as &#39;title&#39;, but also to select all properties on &#39;post.Post&#39;, you would use: <code>select post.Post.name as title, * from post.Post</code>
</p>
<a id="Aliasing_Classes" name="Aliasing_Classes"></a><h4>Aliasing Classes</h4>

<p><code>from <i>class</i> as <i>classAlias</i></code>
</p>
<p>It is also possible to alias <i>class</i> declarations in your From statements. This is useful for writing complicated Where statements, and also for ease of development.
</p>
<p>For example, to give the class &#39;post.Post&#39; the alias of &#39;Post&#39; for the query, simply use: <code>from post.Post as Post</code>
</p>
<a id="Selecting_properties_from_aliased_classes" name="Selecting_properties_from_aliased_classes"></a><h4>Selecting properties from aliased classes</h4>

<p><code>select <i>classAlias</i>.<i>property</i> from <i>class</i> as <i>classAlias</i> </code>
</p>
<p>When aliasing <i>class</i>es, you <b>must</b> refer to them via their <i>classAlias</i>, and not via their full <i>class</i>.
</p>
<p>Thus, when selecting a specific property from an aliased <i>class</i>, it is imperative that you preface the statement with the <i>classAlias</i>
</p>
<p>For example, when selecting the &#39;name&#39; property on a &#39;post.Post&#39; object in the TQL script which has been aliased to &#39;Post&#39;, the TQL must look like: <code>select Post.name from post.Post as Post</code>
</p>
<a id="Where_statements_with_operators" name="Where_statements_with_operators"></a><h4>Where statements with operators</h4>

<p><code> from <i>class</i> where <i>class</i>.<i>property</i> ( = | &#62; | &#60; | != | &#60;&#62; | &#60;= | &#62;= | like ) ( <i>mappedParameter</i> | ( <i>class</i> | <i>classAlias</i> ).<i>property</i> ) </code>
</p>
<p>TQL also has Where statements, in which you can place conditional statements to filter out data from your TQL queries.
</p>
<p>For example, to get a list of Posts, with a filter on a &#39;like&#39; condition: <code>from post.Post where post.Post like :name</code>. From there you are able to set the <i>mappedParameter</i> to a value using the TQL Query object, as described above.
</p>
<a id="Where_statement_with_an_IN_statement" name="Where_statement_with_an_IN_statement"></a><h4>Where statement with an IN statement</h4>

<p><code> from <i>class</i> where <i>class</i>.<i>property</i> [NOT] IN &#34;(&#34; ( <i>mappedParameter</i> | <i>subSelectStatement</i> ) &#34;)&#34; </code>
</p>
<p>Where statements can utilise IN statements, in the same way that SQL can. IN statements can either take a <i>mappedParameter</i>, or a TQL subselect statement.
</p>
<p>For example, if your using a <i>mappedParameter</i> statement within your TQL script, it could look something like: <code>select from post.Post where post.Post.IDPost IN ( :idpostList )</code>. From there you would be setting the <i>mappedParameter</i> via the query object, most likely with the &#39;list&#39; argument set to true.
</p>
<p>You can also use a sub select within an IN statement. A sub select <b>must</b> have only a single property selected on it. For example: <code>from post.Post where post.Post.name IN ( select user.User.name from user.User )</code> will select all Posts with the same name as a User.
</p>
<a id="Where_statement_with_a_NULL_statement" name="Where_statement_with_a_NULL_statement"></a><h4>Where statement with a NULL statement</h4>

<p><code> from <i>class</i> where <i>class</i>.<i>property</i> IS [NOT] NULL </code>
</p>
<p>Where Statements can also contains conditions against database NULL values. For example, to get all Posts where the Name of the post is NULL: <code>from post.Post where post.Post.name IS NULL</code>
</p>
<a id="Where_statement_with_combinations_of_operators%2C_NULL_and_IN_statements" name="Where_statement_with_combinations_of_operators%2C_NULL_and_IN_statements"></a><h4>Where statement with combinations of operators, NULL and IN statements</h4>

<p>A combination of operator, NULL, and IN statements can be made, seperated by &#39;and&#39; or &#39;or&#39; boolean operators, as well as grouped with parenthesise.
</p>
<p>For example:
</p>
<p><code /></p>
<pre>
 	from
 		post.Post
 	where
 		post.Post.createdDate &#62;= :createDate
 		AND
 		(
 			post.Post.body like :search
 			OR
 			post.Post.name like :search

 		)
</pre>

<p>will select all Posts that were created past a certain date, and whose Name or Body is LIKE a certain search term.
</p>
<a id="Where_statements_with_aliased_classes" name="Where_statements_with_aliased_classes"></a><h4>Where statements with aliased classes</h4>

<p><code> from <i>class</i> as <i>classAlias</i> where <i>classAlias</i>.<i>property</i> ... </code>
</p>
<p>In the same way that selecting <i>properties</i> from an aliased <i>class</i>, in Where statement, if a <i>class</i> has been aliased, it <b>must</b> be referred to by it&#39;s <i>classAlias</i>, rather than by it&#39;s full name.
</p>
<p>For example: <code>from post.Post as Post where Post.name != :name</code> we have used the <i>classAlias</i> of &#39;Post&#39; as appropriate in the Where statement.
</p>
<a id="Auto_Joins" name="Auto_Joins"></a><h4>Auto Joins</h4>

<p><code>from <i>class</i> [as <i>classAlias</i>] [ join <i>class</i> [as <i>classAlias</i>] ]*</code>
</p>
<p>Since Transfer knows about the relationships between classes and therefore thier corresponding tables, TQL can be used to automatically build SQL join statement for you.
</p>
<p>For example, if we assume that &#39;post.Post&#39; has a <i>onetomany</i> relationship to &#39;post.Comments&#39;, we could join all posts to their comments simply by using the script: <code>from post.Post join post.Comments</code>
</p>
<p>To continue that, if we wanted the Post joined with it&#39;s Comments and the User that created the Post, we could also have: <code>from post.Post join post.Comment join user.User</code>
</p>
<a id="Specific_Join" name="Specific_Join"></a><h4>Specific Join</h4>

<p><code> from <i>class</i> [as <i>classAlias</i>] join <i>class</i> [as <i>classAlias</i>] ON ( <i>class</i> | <i>classAlias</i> ).<i>composite</i> [ ( and | or ) ( <i>class</i> | <i>classAlias</i> ).<i>composite</i> ]* </code>
</p>
<p>Sometimes when there are multiple relationships between <i>classs</i>es, you will want to only specify a particular relationship, or set of relationships that you wish to join on. This is possible by specifiying the name of the composite element in a ON statement.
</p>
<p>For example, if a &#39;post.Post&#39; had relationships to two &#39;user.User&#39;s, one a the user that created it, and a user that the Post is about, we could specify that we only want the Author to be joined by saying:
</p>
<p><code /></p>
<pre>
 	from post.Post as Post
 		join user.User 
 			ON Post.Author
</pre>

<p>where &#39;Author&#39; is the name of the <i>manytoone</i> composite element on the &#39;post.Post&#39; object.
</p>
<a id="Manual_Joins" name="Manual_Joins"></a><h4>Manual Joins</h4>

<p><code> from <i>class</i> [as <i>classAlias</i>] join <i>class</i> [as <i>classAlias</i>] ON ( <i>class</i> | <i>classAlias</i> ).<i>property</i> ( ( = | &#60; | ... )... | IN... | IS [NOT] NULL... ) [ (AND|OR)...] </code>
</p>
<p>Depending on your object configuration file, there may be no relationship for the &#39;join&#39; to follow, in that case it is possible to specify joins in almost exactly the same way you do in SQL, with the properties of the configured <i>class</i>es.
</p>
<p>These conditions follow the same patterns as conditions in Where statements.
</p>
<p>For example, to join all &#39;post.Post&#39;s with &#39;user.User&#39; on their name property:
</p>
<p><code /></p>
<pre>
 	from
 		post.Post as Post
 			join
 				user.User as Author
 					ON Author.name = Post.name
</pre>

<a id="Multiple_Joins" name="Multiple_Joins"></a><h4>Multiple Joins</h4>

<p>Multiple joins on a single query may be executed, including Joins of different types, for example:
</p>

<p><code /></p>
<pre> 
from 
 	post.Post as Post 
 	join 
 	post.Comments 
 	join 
 	user.User as User 
 		on Post.Author 
 	join
 	User.UserSetting as Setting
 		on User.settingKey = Setting.key
</pre>


<a id="Left_and_Right_Outer_Joins" name="Left_and_Right_Outer_Joins"></a><h4>Left and Right Outer Joins</h4>

<p><code> from <i>class</i> [[ left | right ] outer] join <i>class</i> </code>
</p>
<p>It is also possible to do outer joins with TQL. By default, TQL performs INNER JOIN statements on a &#39;join&#39;, but you can specify an outer join as well. By default, TQL performs a LEFT OUTER JOIN, but you can specify a RIGHT OUTER JOIN as required.
</p>
<p>For example, to do an outer join on Users with their Posts: <code>from user.User outer join post.Post</code>
</p>
<a id="Order_By" name="Order_By"></a><h4>Order By</h4>

<p><code> from <i>class</i> [as <i>classAlias</i>] order by ( <i>class</i> | <i>classAlias</i> ).<i>property</i> [ asc | desc ] [ , ( <i>class</i> | <i>classAlias</i> ).<i>property</i> [ asc | desc ] ]* </code>
</p>
<p>In the same way you can do Order By statements in SQL to order your rows in your query, you can also do so in TQL.
</p>
<p>For example, to order a list of Users by their name: <code>from user.User order by user.User.name</code>
</p>
<a id="Not_supported_in_TQL" name="Not_supported_in_TQL"></a><h4>Not supported in TQL</h4>


<ul>
<li>Aggregate functions
</li>
<li>SQL Functions
</li>
<li>Subselect in FROM statements.
</li>
<li>Subselect in SELECT Column statements.
</li></ul>
