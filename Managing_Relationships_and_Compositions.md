<h2>Managing Relationships and Compositions</h2>

<p>While we manage relationships in our physical database using Primary Keys and Foreign Keys, in Transfer we define our relationships in terms of Objects.
</p>
<p>Transfer does not use the concept of foreign keys, rather it uses <i>Object Composition</i>, meaning that relationships are created by defining Objects that contain other Objects.
</p>
<p>So in Transfer a relationship is manifested as an Object that exists <i>inside</i> another Object. For example, a Blog Post is written by a User. In our physical database the Blog Post table may have a foreign key that points back to the User table. With Transfer we&#39;d have a Blog Post object that <i>contains</i> a User object.
</p>
<p>Since relationships always map back to a foreign key in your database, let&#39;s start by looking at a sample database, and from there we will look at how it is represented with Objects via composition.
</p>
<a id="Sample_Database" name="Sample_Database"></a><h3>Sample Database</h3>

<p>This database is used by the tBlog sample application, which can be <a href="wiki/Example_Code.cfm" id="w">downloaded here</a>. It is comprised of 5 tables, each of which is required to support the blog application:
</p>
<a id="Table:_tbl_User" name="Table:_tbl_User"></a><h4>Table: tbl_User</h4>

<p>Purpose: Each blog post is owned by a single user. Those user records are stored in this table.
</p>

<div style="page-break-inside:	avoid;">
<table border="1" cellpadding="3" width="50%">
<tr>
<td width="33%"><b>Column</b>
</td>
<td width="33%"><b>Datatype</b>
</td>
<td width="33%"><b>Purpose</b>
</td></tr>
<tr>
<td width="33%">IDUser
</td>
<td width="33%">numeric
</td>
<td width="33%">Primary Key (auto-generated)
</td></tr>
<tr>
<td width="33%">User_Name
</td>
<td width="33%">string
</td>
<td width="33%">The name of the User
</td></tr>
<tr>
<td width="33%">User_Email
</td>
<td width="33%">string
</td>
<td width="33%">The email address of the User
</td></tr></table></div>

<a id="Table:_tbl_Post" name="Table:_tbl_Post"></a><h4>Table: tbl_Post</h4>

<p>Purpose: The records for individual blog posts are stored in this table.
</p>

<div style="page-break-inside:	avoid;">
<table border="1" cellpadding="3" width="50%">
<tr>
<td width="33%"><b>Column</b>
</td>
<td width="33%"><b>Datatype</b>
</td>
<td width="33%"><b>Purpose</b>
</td></tr>
<tr>
<td width="33%">IDPost
</td>
<td width="33%">numeric
</td>
<td width="33%">Primary Key (auto-generated)
</td></tr>
<tr>
<td width="33%">lnkIDUser
</td>
<td width="33%">numeric
</td>
<td width="33%">Foreign Key back to tbl_User, links the Post with its corresponding User
</td></tr>
<tr>
<td width="33%">post_Title
</td>
<td width="33%">string
</td>
<td width="33%">The title of the Post
</td></tr>
<tr>
<td width="33%">post_Body
</td>
<td width="33%">string
</td>
<td width="33%">The contents of the Post
</td></tr>
<tr>
<td width="33%">post_DateTime
</td>
<td width="33%">datetime
</td>
<td width="33%">The date/time that the Post was added
</td></tr></table></div>

<a id="Table:_tbl_Comment" name="Table:_tbl_Comment"></a><h4>Table: tbl_Comment</h4>

<p>Purpose: Each blog post can have multiple comments associated with it. The records for those comments are stored in this table.
</p>


<div style="page-break-inside:	avoid;">
<table border="1" cellpadding="3" width="50%">
<tr>
<td width="33%"><b>Column</b>
</td>
<td width="33%"><b>Datatype</b>
</td>
<td width="33%"><b>Purpose</b>
</td></tr>
<tr>
<td width="33%">IDComment
</td>
<td width="33%">numeric
</td>
<td width="33%">Primary Key (auto-generated)
</td></tr>
<tr>
<td width="33%">lnkIDPost
</td>
<td width="33%">numeric
</td>
<td width="33%">Foreign Key back to tbl_Post, links the Comment with its corresponding Post
</td></tr>
<tr>
<td width="33%">comment_Name
</td>
<td width="33%">string
</td>
<td width="33%">The name associated with the Comment
</td></tr>
<tr>
<td width="33%">comment_Value
</td>
<td width="33%">string
</td>
<td width="33%">The text of the Comment
</td></tr>
<tr>
<td width="33%">comment_DateTime
</td>
<td width="33%">datetime
</td>
<td width="33%">The date/time that the Post was added
</td></tr></table></div>


<a id="Table:_tbl_Category" name="Table:_tbl_Category"></a><h4>Table: tbl_Category</h4>

<p>Purpose: Blog posts can be assigned to categories. The records that describe each category are stored in this table.
</p>


<div style="page-break-inside:	avoid;">
<table border="1" cellpadding="3" width="50%">
<tr>
<td width="33%"><b>Column</b>
</td>
<td width="33%"><b>Datatype</b>
</td>
<td width="33%"><b>Purpose</b>
</td></tr>
<tr>
<td width="33%">IDCategory
</td>
<td width="33%">numeric
</td>
<td width="33%">Primary Key (auto-generated)
</td></tr>
<tr>
<td width="33%">category_Name
</td>
<td width="33%">string
</td>
<td width="33%">The name of the Category
</td></tr>
<tr>
<td width="33%">category_OrderIndex
</td>
<td width="33%">string
</td>
<td width="33%">Used for sorting Categories for output
</td></tr>
<tr>
<td width="33%">comment_DateTime
</td>
<td width="33%">datetime
</td>
<td width="33%">The date/time that the Post was added
</td></tr></table></div>


<a id="Table:_lnk_PostCategory" name="Table:_lnk_PostCategory"></a><h4>Table: lnk_PostCategory</h4>

<p>Purpose: Each blog post can be assigned to multiple categories, and each category can have multiple blog posts assigned to it. The records that keep track of the link between a single blog post and a single category are stored in this table.
</p>

<div style="page-break-inside:	avoid;">
<table border="1" cellpadding="3" width="50%">
<tr>
<td width="33%"><b>Column</b>
</td>
<td width="33%"><b>Datatype</b>
</td>
<td width="33%"><b>Purpose</b>
</td></tr>
<tr>
<td width="33%">lnkIDPost
</td>
<td width="33%">numeric
</td>
<td width="33%">Foreign Key back to tbl_Post
</td></tr>
<tr>
<td width="33%">lnkIDCategory
</td>
<td width="33%">numeric
</td>
<td width="33%">Foreign Key back to tbl_Category
</td></tr></table></div>



<a id="Where_Are_the_relationships%3F" name="Where_Are_the_relationships%3F"></a><h3>Where Are the relationships?</h3>

<p>As mentioned above, relationships in Transfer are always manifested in your database as foreign keys. So, if we want to find the relationships in our database we look for foreign keys. The sample database contains four foreign keys:
</p>
<p><i>tbl_post.lnkIDUser</i> implements a one-to-many relationship between Users and Posts.
<i>tbl_comment.lnkIDPost</i> implements a one-to-many relationship between Posts and Comments.
<i>lnk_postcategory.lnkIDPost</i> plus <i>lnk_postcategory.lnkIDCategory</i> implement a many-to-many relationship between Posts and Categories.
</p>
<p>Note that when talking about foreign keys in a relational database we only use the term one-to-many. In terms of your physical database Transfer&#39;s concepts of <i>OneToMany</i> and <i>ManyToOne</i> are identical. You cannot differentiate between a <i>OneToMany</i> and a <i>ManyToOne</i> in your physical database - they are both implemented via a foreign key.
</p>
<p>That means that when creating a Transfer relationship from a one-to-many, as a result of a foreign key in our database, we need to decide whether to model that to Transfer as a <i>OneToMany</i> or a <i>ManyToOne</i>. Note that this decision must be made. You cannot define both a <i>OneToMany</i> and a <i>ManyToOne</i> to Transfer for a single foreign key in your database. More on how to make this decision can be found below.
</p>
<p>The many-to-many is more straightforward. A many-to-many in your database, implemented via a linking table, becomes a <i>ManyToMany</i> in Transfer. The one exception to this is if you are storing data in your linking table that is not just the two foreign keys. If you are storing additional data in your linking table you cannot use Transfer&#39;s built-in <i>ManyToMany</i> support. You must model that as a combination of <i>ManyToOne</i> and/or <i>OneToMany</i> relationships. A simple rule to follow is that if you have more than 2 columns in your linking table, not including a auto-generated primary key, you cannot use a <i>ManyToMany</i> relationship.
</p>
<a id="OneToMany_or_ManyToOne%3F" name="OneToMany_or_ManyToOne%3F"></a><h3>OneToMany or ManyToOne?</h3>

<p>So, how does one decide whether to model a one-to-many in a database as a <i>OneToMany</i> or a <i>ManyToOne</i>?
</p>
<p>First it is important to understand the difference between a <i>OneToMany</i> and <i>ManyToOne</i> in Transfer, quoting from another part of the wiki:
</p>
<p><i>OneToMany</i> composition is useful when you wish for TransferObjects on both sides of the relationship to see each other, or for the Parent to have a collection of the child objects attached to it.
</p>
<p>A <i>ManyToOne</i> collection is useful when, either for application design, or performance reasons, you only want an Objects to load one side of the relationship, and not generate a collection of Objects.
</p>
<p>For example, we have a series of Comments on a Blog Post, we want the Post to have a collection of Comments on it, so we would use a <i>OneToMany</i> (we assume we won&#39;t have too many Comments per Blog Post).
</p>
<p>However, if we had a Product which could be included in hundreds of Orders, we would build our Order object with a <i>ManyToOne</i> to Product, so that an Order would have a Product attached, but the Product would have no need to be aware of its Orders.
</p>
<p>In other words, you can think of <i>OneToMany</i> as One<b>With</b>Many, and <i>ManyToOne</i> as one of Many<b>With</b>One.
</p>

<a id="ManyToOne" name="ManyToOne"></a><h3>ManyToOne</h3>

<a id="Database_Tables" name="Database_Tables"></a><h4>Database Tables</h4>

<p><b>tbl_User</b>
</p>


<div style="page-break-inside:	avoid;">
<table border="1" cellpadding="3" width="50%">
<tr>
<td width="33%"><b>Column</b>
</td>
<td width="33%"><b>Datatype</b>
</td>
<td width="33%"><b>Purpose</b>
</td></tr>
<tr>
<td width="33%">IDUser
</td>
<td width="33%">numeric
</td>
<td width="33%">Primary Key (auto-generated)
</td></tr>
<tr>
<td width="33%">User_Name
</td>
<td width="33%">string
</td>
<td width="33%">The name of the User
</td></tr>
<tr>
<td width="33%">User_Email
</td>
<td width="33%">string
</td>
<td width="33%">The email address of the User
</td></tr></table></div>


<p><b>tbl_Post</b>
</p>


<div style="page-break-inside:	avoid;">
<table border="1" cellpadding="3" width="50%">
<tr>
<td width="33%"><b>Column</b>
</td>
<td width="33%"><b>Datatype</b>
</td>
<td width="33%"><b>Purpose</b>
</td></tr>
<tr>
<td width="33%">IDPost
</td>
<td width="33%">numeric
</td>
<td width="33%">Primary Key (auto-generated)
</td></tr>
<tr>
<td width="33%">lnkIDUser
</td>
<td width="33%">numeric
</td>
<td width="33%">Foreign Key back to tbl_User, links the Post with its corresponding User
</td></tr>
<tr>
<td width="33%">post_Title
</td>
<td width="33%">string
</td>
<td width="33%">The title of the Post
</td></tr>
<tr>
<td width="33%">post_Body
</td>
<td width="33%">string
</td>
<td width="33%">The contents of the Post
</td></tr>
<tr>
<td width="33%">post_DateTime
</td>
<td width="33%">datetime
</td>
<td width="33%">The date/time that the Post was added
</td></tr></table></div>





<a id="Transfer.xml_Configuration" name="Transfer.xml_Configuration"></a><h4>Transfer.xml Configuration</h4>

<p /><pre class="code">
<b><font color="#7F0055">&#60;package</font></b> name=<font color="#2A00FF">&#34;user&#34;</font><font color="#7F0055">&#62;</font>
	<b><font color="#7F0055">&#60;object</font></b> name=<font color="#2A00FF">&#34;User&#34;</font> table=<font color="#2A00FF">&#34;tbl_User&#34;</font><font color="#7F0055">&#62;</font>
		<b><font color="#7F0055">&#60;id</font></b> name=<font color="#2A00FF">&#34;IDUser&#34;</font> type=<font color="#2A00FF">&#34;numeric&#34;</font><font color="#7F0055">/&#62;</font>
		<b><font color="#7F0055">&#60;property</font></b> name=<font color="#2A00FF">&#34;Name&#34;</font> type=<font color="#2A00FF">&#34;string&#34;</font> column=<font color="#2A00FF">&#34;user_Name&#34;</font><font color="#7F0055">/&#62;</font>
		<b><font color="#7F0055">&#60;property</font></b> name=<font color="#2A00FF">&#34;Email&#34;</font> type=<font color="#2A00FF">&#34;string&#34;</font> column=<font color="#2A00FF">&#34;user_Email&#34;</font><font color="#7F0055">/&#62;</font>
	<b><font color="#7F0055">&#60;/object&#62;</font></b>
<b><font color="#7F0055">&#60;/package&#62;</font></b>

<b><font color="#7F0055">&#60;package</font></b> name=<font color="#2A00FF">&#34;post&#34;</font><font color="#7F0055">&#62;</font>
	<b><font color="#7F0055">&#60;object</font></b> name=<font color="#2A00FF">&#34;Post&#34;</font> table=<font color="#2A00FF">&#34;tbl_Post&#34;</font><font color="#7F0055">&#62;</font>
		<b><font color="#7F0055">&#60;id</font></b> name=<font color="#2A00FF">&#34;IDPost&#34;</font> type=<font color="#2A00FF">&#34;numeric&#34;</font><font color="#7F0055">/&#62;</font>
		<b><font color="#7F0055">&#60;property</font></b> name=<font color="#2A00FF">&#34;Title&#34;</font> type=<font color="#2A00FF">&#34;string&#34;</font> column=<font color="#2A00FF">&#34;post_Title&#34;</font><font color="#7F0055">/&#62;</font>
		<b><font color="#7F0055">&#60;property</font></b> name=<font color="#2A00FF">&#34;Body&#34;</font> type=<font color="#2A00FF">&#34;string&#34;</font> column=<font color="#2A00FF">&#34;post_Body&#34;</font><font color="#7F0055">/&#62;</font>
		<b><font color="#7F0055">&#60;property</font></b> name=<font color="#2A00FF">&#34;DateTime&#34;</font> type=<font color="#2A00FF">&#34;date&#34;</font> column=<font color="#2A00FF">&#34;post_DateTime&#34;</font><font color="#7F0055">/&#62;</font>
		<b><font color="#7F0055">&#60;manytoone</font></b> name=<font color="#2A00FF">&#34;User&#34;</font><font color="#7F0055">&#62;</font>
			<b><font color="#7F0055">&#60;link</font></b> to=<font color="#2A00FF">&#34;user.User&#34;</font> column=<font color="#2A00FF">&#34;lnkIDUser&#34;</font><font color="#7F0055">/&#62;</font>
		<b><font color="#7F0055">&#60;/manytoone&#62;</font></b>
	<b><font color="#7F0055">&#60;/object&#62;</font></b>
<b><font color="#7F0055">&#60;/package&#62;</font></b>
</pre>

<p>Note that we place the <i>ManyToOne</i> declaration in the object whose table contains the foreign key. We tell transfer the name of the column that represents the foreign key, and the name of the object whose table contains the corresponding primary key.
</p>
<a id="Sample_Code" name="Sample_Code"></a><h4>Sample Code</h4>

<p><b>Setting a ManyToOne</b>
</p>
<p /><pre class="code">
<strong><font color="#7F0055">&#60;cfscript&#62;</font></strong>
	post = transfer.new(<font color="#2A00FF">&#34;post.Post&#34;</font>);
	
	post.setTitle(<font color="#2A00FF">&#34;My Title&#34;</font>);
	post.setBody(<font color="#2A00FF">&#34;The body of my post&#34;</font>);
	post.setDateTime(Now());
	
	user = transfer.get(<font color="#2A00FF">&#34;user.User&#34;</font>,1);
	
	post.setUser(user);
	
	transfer.save(post); 
<strong><font color="#7F0055">&#60;/cfscript&#62;</font></strong>
</pre>

<p>In order to set the User for a Post, we must first get the Transfer Object that corresponds to the User, and then pass that into the setUser() method of the Post object.
</p>
<p><b>Getting a ManyToOne</b>
</p>
<p /><pre class="code">
<strong><font color="#7F0055">&#60;cfscript&#62;</font></strong>
	post = transfer.get(<font color="#2A00FF">&#34;post.Post&#34;</font>,1);
	
	<b><font color="#7F0055">if</font></b> (post.hasUser()) {
		user = post.getUser();
	}
<strong><font color="#7F0055">&#60;/cfscript&#62;</font></strong>
</pre>

<p>In order to retrieve the User from a Post, we simply call the getUser() method, which returns a User Transfer Object to us. Note that if it is possible that the User may not be set for the Post (e.g., if the lnkIDUser allows NULLs), it is wise to check for the existence of a User first by calling hasUser().
</p>
<a id="OneToMany" name="OneToMany"></a><h3>OneToMany</h3>

<a id="Database_Tables" name="Database_Tables"></a><h4>Database Tables</h4>

<p><b>tbl_Post</b>
</p>

<div style="page-break-inside:	avoid;">
<table border="1" cellpadding="3" width="50%">
<tr>
<td width="33%"><b>Column</b>
</td>
<td width="33%"><b>Datatype</b>
</td>
<td width="33%"><b>Purpose</b>
</td></tr>
<tr>
<td width="33%">IDPost
</td>
<td width="33%">numeric
</td>
<td width="33%">Primary Key (auto-generated)
</td></tr>
<tr>
<td width="33%">lnkIDUser
</td>
<td width="33%">numeric
</td>
<td width="33%">Foreign Key back to tbl_User, links the Post with its corresponding User
</td></tr>
<tr>
<td width="33%">post_Title
</td>
<td width="33%">string
</td>
<td width="33%">The title of the Post
</td></tr>
<tr>
<td width="33%">post_Body
</td>
<td width="33%">string
</td>
<td width="33%">The contents of the Post
</td></tr>
<tr>
<td width="33%">post_DateTime
</td>
<td width="33%">datetime
</td>
<td width="33%">The date/time that the Post was added
</td></tr></table></div>

<p><b>tbl_Comment</b>
</p>

<div style="page-break-inside:	avoid;">
<table border="1" cellpadding="3" width="50%">
<tr>
<td width="33%"><b>Column</b>
</td>
<td width="33%"><b>Datatype</b>
</td>
<td width="33%"><b>Purpose</b>
</td></tr>
<tr>
<td width="33%">IDComment
</td>
<td width="33%">numeric
</td>
<td width="33%">Primary Key (auto-generated)
</td></tr>
<tr>
<td width="33%">lnkIDPost
</td>
<td width="33%">numeric
</td>
<td width="33%">Foreign Key back to tbl_Post, links the Comment with its corresponding Post
</td></tr>
<tr>
<td width="33%">comment_Name
</td>
<td width="33%">string
</td>
<td width="33%">The name associated with the Comment
</td></tr>
<tr>
<td width="33%">comment_Value
</td>
<td width="33%">string
</td>
<td width="33%">The text of the Comment
</td></tr>
<tr>
<td width="33%">comment_DateTime
</td>
<td width="33%">datetime
</td>
<td width="33%">The date/time that the Post was added
</td></tr></table></div>



<a id="Transfer.xml_Configuration" name="Transfer.xml_Configuration"></a><h4>Transfer.xml Configuration</h4>

<p /><pre class="code">
<b><font color="#7F0055">&#60;package</font></b> name=<font color="#2A00FF">&#34;post&#34;</font><font color="#7F0055">&#62;</font>
	<b><font color="#7F0055">&#60;object</font></b> name=<font color="#2A00FF">&#34;Post&#34;</font> table=<font color="#2A00FF">&#34;tbl_Post&#34;</font><font color="#7F0055">&#62;</font>
		<b><font color="#7F0055">&#60;id</font></b> name=<font color="#2A00FF">&#34;IDPost&#34;</font> type=<font color="#2A00FF">&#34;numeric&#34;</font><font color="#7F0055">/&#62;</font>
		<b><font color="#7F0055">&#60;property</font></b> name=<font color="#2A00FF">&#34;Title&#34;</font> type=<font color="#2A00FF">&#34;string&#34;</font> column=<font color="#2A00FF">&#34;post_Title&#34;</font><font color="#7F0055">/&#62;</font>
		<b><font color="#7F0055">&#60;property</font></b> name=<font color="#2A00FF">&#34;Body&#34;</font> type=<font color="#2A00FF">&#34;string&#34;</font> column=<font color="#2A00FF">&#34;post_Body&#34;</font><font color="#7F0055">/&#62;</font>
		<b><font color="#7F0055">&#60;property</font></b> name=<font color="#2A00FF">&#34;DateTime&#34;</font> type=<font color="#2A00FF">&#34;date&#34;</font> column=<font color="#2A00FF">&#34;post_DateTime&#34;</font><font color="#7F0055">/&#62;</font>
		
		<b><font color="#7F0055">&#60;onetomany</font></b> name=<font color="#2A00FF">&#34;Comment&#34;</font><font color="#7F0055">&#62;</font>
			<b><font color="#7F0055">&#60;link</font></b> to=<font color="#2A00FF">&#34;post.Comment&#34;</font> column=<font color="#2A00FF">&#34;lnkIDPost&#34;</font><font color="#7F0055">/&#62;</font>
			<b><font color="#7F0055">&#60;collection</font></b> type=<font color="#2A00FF">&#34;array&#34;</font><font color="#7F0055">&#62;</font>
				<b><font color="#7F0055">&#60;order</font></b> property=<font color="#2A00FF">&#34;DateTime&#34;</font> order=<font color="#2A00FF">&#34;asc&#34;</font><font color="#7F0055">/&#62;</font>
			<b><font color="#7F0055">&#60;/collection&#62;</font></b>
		<b><font color="#7F0055">&#60;/onetomany&#62;</font></b>
	<b><font color="#7F0055">&#60;/object&#62;</font></b>
	
	<b><font color="#7F0055">&#60;object</font></b> name=<font color="#2A00FF">&#34;Comment&#34;</font> table=<font color="#2A00FF">&#34;tbl_Comment&#34;</font><font color="#7F0055">&#62;</font>
		<b><font color="#7F0055">&#60;id</font></b> name=<font color="#2A00FF">&#34;IDComment&#34;</font> type=<font color="#2A00FF">&#34;numeric&#34;</font><font color="#7F0055">/&#62;</font>
		<b><font color="#7F0055">&#60;property</font></b> name=<font color="#2A00FF">&#34;Name&#34;</font> type=<font color="#2A00FF">&#34;string&#34;</font> column=<font color="#2A00FF">&#34;comment_Name&#34;</font><font color="#7F0055">/&#62;</font>
		<b><font color="#7F0055">&#60;property</font></b> name=<font color="#2A00FF">&#34;Value&#34;</font> type=<font color="#2A00FF">&#34;string&#34;</font> column=<font color="#2A00FF">&#34;comment_Value&#34;</font><font color="#7F0055">/&#62;</font>
		<b><font color="#7F0055">&#60;property</font></b> name=<font color="#2A00FF">&#34;DateTime&#34;</font> type=<font color="#2A00FF">&#34;date&#34;</font> column=<font color="#2A00FF">&#34;comment_DateTime&#34;</font><font color="#7F0055">/&#62;</font>
	<b><font color="#7F0055">&#60;/object&#62;</font></b>
<b><font color="#7F0055">&#60;/package&#62;</font></b>
</pre>

<p>Note that we place the <i>OneToMany</i> declaration in the object whose table <b>does not contain</b> the foreign key. We refer to that object as the Parent. We tell Transfer to link back to the object whose table contains the foreign key. We refer to that object as the Child. We must specify the name of the column in the Child table that represents the foreign key.
</p>
<p>Because a <i>OneToMany</i> creates a collection, we need to tell Transfer whether that collection should be an array or a structure. If it is to be an array, we can optionally specify a sort sequence for the items in that array. This sort sequence must point to a property in the Child object.
</p>
<p>We can also ask Transfer for create the collection as a structure, for example:
</p>
<p /><pre class="code">
<b><font color="#7F0055">&#60;onetomany</font></b> name=<font color="#2A00FF">&#34;Comment&#34;</font><font color="#7F0055">&#62;</font>
	<b><font color="#7F0055">&#60;link</font></b> to=<font color="#2A00FF">&#34;post.Comment&#34;</font> column=<font color="#2A00FF">&#34;lnkIDPost&#34;</font><font color="#7F0055">/&#62;</font>
		<b><font color="#7F0055">&#60;collection</font></b> type=<font color="#2A00FF">&#34;struct&#34;</font><font color="#7F0055">&#62;</font>
		<b><font color="#7F0055">&#60;key</font></b> property=<font color="#2A00FF">&#34;DateTime&#34;</font><font color="#7F0055">/&#62;</font>
	<b><font color="#7F0055">&#60;/collection&#62;</font></b>
<b><font color="#7F0055">&#60;/onetomany&#62;</font></b>
</pre>

<p>In this case we&#39;re asking for a struct, the keys of which are the values of the DateTime property in each of the Child objects. Note that the key values must be unique for a given Parent.
</p>


<a id="Sample_Code" name="Sample_Code"></a><h4>Sample Code</h4>

<p><b>Setting a OneToMany</b>
</p>
<p /><pre class="code">
<strong><font color="#7F0055">&#60;cfscript&#62;</font></strong>
	comment = transfer.new(<font color="#2A00FF">&#34;post.Comment&#34;</font>);
	
	comment.setName(<font color="#2A00FF">&#34;Bob Silverberg&#34;</font>);
	comment.setValue(<font color="#2A00FF">&#34;The content of my comment&#34;</font>);
	comment.setDateTime(Now());
	
	post = transfer.get(<font color="#2A00FF">&#34;post.Post&#34;</font>,1);
	
	comment.setParentPost(post);
	
	transfer.save(comment);
<strong><font color="#7F0055">&#60;/cfscript&#62;</font></strong>
</pre>

<p>In order to set the Post for a Comment (which is the same as adding a Comment to a Post), we must first get the Transfer Object that corresponds to the Post, and then pass that into the setParentPost() method of the Comment object.
</p>
<p><b>Removing a OneToMany</b>
</p>
<p /><pre class="code">
<strong><font color="#7F0055">&#60;cfscript&#62;</font></strong>
	comment = transfer.get(<font color="#2A00FF">&#34;post.Comment&#34;</font>,1);
	
	comment.removeParentPost();
	
	transfer.save(comment);
<strong><font color="#7F0055">&#60;/cfscript&#62;</font></strong>
</pre>

<p>That will set the value of the foreign key in tbl_Comment to NULL, and will remove the Comment object from the collection stored in the Post object.
</p>

<p><b>Getting a Parent</b>
</p><pre class="code">
<strong><font color="#7F0055">&#60;cfscript&#62;</font></strong>
	comment = transfer.get(<font color="#2A00FF">&#34;post.Comment&#34;</font>,1);
	
	<b><font color="#7F0055">if</font></b> (comment.hasParentPost()) {
		post = comment.getParentPost();
	}
<strong><font color="#7F0055">&#60;/cfscript&#62;</font></strong>
</pre>

<p>In order to retrieve the Post for a Comment, we simply call the getParentPost() method, which returns a Post Transfer Object to us. Note that if it is possible that the Post may not be set for the Comment (e.g., if the lnkIDPost allows NULLs), it is wise to check for the existence of a Post first by calling hasParentPost(). In our example application this would be unnecessary, as it doesn&#39;t make sense to have a Comment that doesn&#39;t belong to a Post.
</p>
<p><b>Getting a Collection</b>
</p><pre class="code">
<strong><font color="#7F0055">&#60;cfscript&#62;</font></strong>
	post = transfer.get(<font color="#2A00FF">&#34;post.Post&#34;</font>,1);
	
	comments = post.getCommentArray();
<strong><font color="#7F0055">&#60;/cfscript&#62;</font></strong>
</pre>

<p>That will return an array that contains one Comment Transfer Object for each Comment that exists for the given Post.
</p>

<p><b>Getting a Child</b>
</p>
<p /><pre class="code">
<strong><font color="#7F0055">&#60;cfscript&#62;</font></strong>
	post = transfer.get(<font color="#2A00FF">&#34;post.Post&#34;</font>,1);
	
	comment = post.getComment(1);
<strong><font color="#7F0055">&#60;/cfscript&#62;</font></strong>
</pre>

<p>That will return a Comment Transfer Object that is the first Child found in the Post&#39;s collection of Comments. Note that this will throw an error if the child requested does not exist in the collection.
</p>

<a id="ManyToMany" name="ManyToMany"></a><h3>ManyToMany</h3>

<a id="Database_Tables" name="Database_Tables"></a><h4>Database Tables</h4>

<p><b>tbl_Post</b>
</p>

<div style="page-break-inside:	avoid;">
<table border="1" cellpadding="3" width="50%">
<tr>
<td width="33%"><b>Column</b>
</td>
<td width="33%"><b>Datatype</b>
</td>
<td width="33%"><b>Purpose</b>
</td></tr>
<tr>
<td width="33%">IDPost
</td>
<td width="33%">numeric
</td>
<td width="33%">Primary Key (auto-generated)
</td></tr>
<tr>
<td width="33%">lnkIDUser
</td>
<td width="33%">numeric
</td>
<td width="33%">Foreign Key back to tbl_User, links the Post with its corresponding User
</td></tr>
<tr>
<td width="33%">post_Title
</td>
<td width="33%">string
</td>
<td width="33%">The title of the Post
</td></tr>
<tr>
<td width="33%">post_Body
</td>
<td width="33%">string
</td>
<td width="33%">The contents of the Post
</td></tr>
<tr>
<td width="33%">post_DateTime
</td>
<td width="33%">datetime
</td>
<td width="33%">The date/time that the Post was added
</td></tr></table></div>


<p><b>tbl_Category</b>
</p>


<div style="page-break-inside:	avoid;">
<table border="1" cellpadding="3" width="50%">
<tr>
<td width="33%"><b>Column</b>
</td>
<td width="33%"><b>Datatype</b>
</td>
<td width="33%"><b>Purpose</b>
</td></tr>
<tr>
<td width="33%">IDCategory
</td>
<td width="33%">numeric
</td>
<td width="33%">Primary Key (auto-generated)
</td></tr>
<tr>
<td width="33%">category_Name
</td>
<td width="33%">string
</td>
<td width="33%">The name of the Category
</td></tr>
<tr>
<td width="33%">category_OrderIndex
</td>
<td width="33%">string
</td>
<td width="33%">Used for sorting Categories for output
</td></tr>
<tr>
<td width="33%">comment_DateTime
</td>
<td width="33%">datetime
</td>
<td width="33%">The date/time that the Post was added
</td></tr></table></div>


<p><b>lnk_PostCategory</b>
</p>


<div style="page-break-inside:	avoid;">
<table border="1" cellpadding="3" width="50%">
<tr>
<td width="33%"><b>Column</b>
</td>
<td width="33%"><b>Datatype</b>
</td>
<td width="33%"><b>Purpose</b>
</td></tr>
<tr>
<td width="33%">lnkIDPost
</td>
<td width="33%">numeric
</td>
<td width="33%">Foreign Key back to tbl_Post
</td></tr>
<tr>
<td width="33%">lnkIDCategory
</td>
<td width="33%">numeric
</td>
<td width="33%">Foreign Key back to tbl_Category
</td></tr></table></div>

<a id="Transfer.xml_Configuration" name="Transfer.xml_Configuration"></a><h4>Transfer.xml Configuration</h4>

<p /><pre class="code">
<b><font color="#7F0055">&#60;package</font></b> name=<font color="#2A00FF">&#34;post&#34;</font><font color="#7F0055">&#62;</font>
	<b><font color="#7F0055">&#60;object</font></b> name=<font color="#2A00FF">&#34;Post&#34;</font> table=<font color="#2A00FF">&#34;tbl_Post&#34;</font><font color="#7F0055">&#62;</font>
		<b><font color="#7F0055">&#60;id</font></b> name=<font color="#2A00FF">&#34;IDPost&#34;</font> type=<font color="#2A00FF">&#34;numeric&#34;</font><font color="#7F0055">/&#62;</font>
		<b><font color="#7F0055">&#60;property</font></b> name=<font color="#2A00FF">&#34;Title&#34;</font> type=<font color="#2A00FF">&#34;string&#34;</font> column=<font color="#2A00FF">&#34;post_Title&#34;</font><font color="#7F0055">/&#62;</font>
		<b><font color="#7F0055">&#60;property</font></b> name=<font color="#2A00FF">&#34;Body&#34;</font> type=<font color="#2A00FF">&#34;string&#34;</font> column=<font color="#2A00FF">&#34;post_Body&#34;</font><font color="#7F0055">/&#62;</font>
		<b><font color="#7F0055">&#60;property</font></b> name=<font color="#2A00FF">&#34;DateTime&#34;</font> type=<font color="#2A00FF">&#34;date&#34;</font> column=<font color="#2A00FF">&#34;post_DateTime&#34;</font><font color="#7F0055">/&#62;</font>
		
		<b><font color="#7F0055">&#60;manytomany</font></b> name=<font color="#2A00FF">&#34;Category&#34;</font> table=<font color="#2A00FF">&#34;lnk_PostCategory&#34;</font><font color="#7F0055">&#62;</font>
			<b><font color="#7F0055">&#60;link</font></b> to=<font color="#2A00FF">&#34;post.Post&#34;</font> column=<font color="#2A00FF">&#34;lnkIDPost&#34;</font><font color="#7F0055">/&#62;</font>
			<b><font color="#7F0055">&#60;link</font></b> to=<font color="#2A00FF">&#34;system.Category&#34;</font> column=<font color="#2A00FF">&#34;lnkIDCategory&#34;</font><font color="#7F0055">/&#62;</font>
			<b><font color="#7F0055">&#60;collection</font></b> type=<font color="#2A00FF">&#34;array&#34;</font><font color="#7F0055">&#62;</font>
				<b><font color="#7F0055">&#60;order</font></b> property=<font color="#2A00FF">&#34;OrderIndex&#34;</font> order=<font color="#2A00FF">&#34;asc&#34;</font><font color="#7F0055">/&#62;</font>
			<b><font color="#7F0055">&#60;/collection&#62;</font></b>
		<b><font color="#7F0055">&#60;/manytomany&#62;</font></b>
	<b><font color="#7F0055">&#60;/object&#62;</font></b>
<b><font color="#7F0055">&#60;/package&#62;</font></b>

<b><font color="#7F0055">&#60;package</font></b> name=<font color="#2A00FF">&#34;system&#34;</font><font color="#7F0055">&#62;</font>
	<b><font color="#7F0055">&#60;object</font></b> name=<font color="#2A00FF">&#34;Category&#34;</font> table=<font color="#2A00FF">&#34;tbl_Category&#34;</font><font color="#7F0055">&#62;</font>
		<b><font color="#7F0055">&#60;id</font></b> name=<font color="#2A00FF">&#34;IDCategory&#34;</font> type=<font color="#2A00FF">&#34;numeric&#34;</font><font color="#7F0055">/&#62;</font>
		<b><font color="#7F0055">&#60;property</font></b> name=<font color="#2A00FF">&#34;Name&#34;</font> type=<font color="#2A00FF">&#34;string&#34;</font> column=<font color="#2A00FF">&#34;category_Name&#34;</font><font color="#7F0055">/&#62;</font>
		<b><font color="#7F0055">&#60;property</font></b> name=<font color="#2A00FF">&#34;OrderIndex&#34;</font> type=<font color="#2A00FF">&#34;numeric&#34;</font> column=<font color="#2A00FF">&#34;category_OrderIndex&#34;</font><font color="#7F0055">/&#62;</font>
	<b><font color="#7F0055">&#60;/object&#62;</font></b>
<b><font color="#7F0055">&#60;/package&#62;</font></b>
</pre>

<p>Note that we place the <i>ManyToMany</i> declaration in the object from which we wish to navigate. Because <i>ManyToMany</i> is not bi-directional, we must choose one object which will be the starting point for manipulating the relationship. We will refer to that object as the Parent. We will refer to the object that represents the other side of the <i>ManyToMany</i> relationship as the Child. We tell transfer the name of the table in our database that is used to record the links between the two objects. We also need to tell transfer the names of the foreign key columns in that table, as well as which object each foreign key points to. Note that we must record the link to the Parent object first in the configuration file.
</p>
<p>Because a <i>ManyToMany</i> creates a collection, we need to tell Transfer whether that collection should be an array or a structure. If it is to be an array, we can optionally specify a sort sequence for the items in that array. This sort sequence must point to a property in the Child object.
</p>
<p>We can also ask Transfer for create the collection as a structure, for example:
</p>
<p /><pre class="code">
<b><font color="#7F0055">&#60;manytomany</font></b> name=<font color="#2A00FF">&#34;Category&#34;</font> table=<font color="#2A00FF">&#34;lnk_PostCategory&#34;</font><font color="#7F0055">&#62;</font>
	<b><font color="#7F0055">&#60;link</font></b> to=<font color="#2A00FF">&#34;post.Post&#34;</font> column=<font color="#2A00FF">&#34;lnkIDPost&#34;</font><font color="#7F0055">/&#62;</font>
	<b><font color="#7F0055">&#60;link</font></b> to=<font color="#2A00FF">&#34;system.Category&#34;</font> column=<font color="#2A00FF">&#34;lnkIDCategory&#34;</font><font color="#7F0055">/&#62;</font>
	<b><font color="#7F0055">&#60;collection</font></b> type=<font color="#2A00FF">&#34;struct&#34;</font><font color="#7F0055">&#62;</font>
		<b><font color="#7F0055">&#60;key</font></b> property=<font color="#2A00FF">&#34;OrderIndex&#34;</font><font color="#7F0055">/&#62;</font>
	<b><font color="#7F0055">&#60;/collection&#62;</font></b>
<b><font color="#7F0055">&#60;/manytomany&#62;</font></b>
</pre>

<p>In this case we&#39;re asking for a struct, the keys of which are the values of the OrderIndex property in each of the Child objects. Note that these values must be unique for a given Parent.
</p>
<a id="Sample_Code" name="Sample_Code"></a><h4>Sample Code</h4>

<p><b>Setting a ManyToMany</b>
</p>
<p /><pre class="code">
<strong><font color="#7F0055">&#60;cfscript&#62;</font></strong>
	post = transfer.new(<font color="#2A00FF">&#34;post.Post&#34;</font>);
	
	post.setTitle(<font color="#2A00FF">&#34;My Title&#34;</font>);
	post.setBody(<font color="#2A00FF">&#34;The body of my post&#34;</font>);
	post.setDateTime(Now());
	
	category = transfer.get(<font color="#2A00FF">&#34;system.Category&#34;</font>,1);
	
	post.addCategory(category);
	
	transfer.save(post); 
<strong><font color="#7F0055">&#60;/cfscript&#62;</font></strong>
</pre>

<p>In order to add a Category to a Post, we must first get the Transfer Object that corresponds to the Category, and then pass that into the addCategory() method of the Post object.
</p>

<p><b>Removing a ManyToMany</b>
</p>
<p /><pre class="code">
<strong><font color="#7F0055">&#60;cfscript&#62;</font></strong>
	post = transfer.get(<font color="#2A00FF">&#34;post.Post&#34;</font>,1);
	
	category = transfer.get(<font color="#2A00FF">&#34;system.Category&#34;</font>,1);
	
	post.removeCategory(category);
	
	transfer.save(post);
<strong><font color="#7F0055">&#60;/cfscript&#62;</font></strong>
</pre>

<p>In order to remove a Category from a Post, we must first get the Transfer Object that corresponds to the Category, and then pass that into the removeCategory() method of the Post object.
</p>
<p><b>Clearing all ManyToManys</b>
</p>
<p /><pre class="code">
<strong><font color="#7F0055">&#60;cfscript&#62;</font></strong>
	post = transfer.get(<font color="#2A00FF">&#34;post.Post&#34;</font>,1);
	
	post.clearCategory();
	
	transfer.save(post);
<strong><font color="#7F0055">&#60;/cfscript&#62;</font></strong>
</pre>

<p>That will remove all Categories from the Post.
</p>
<p><b>Getting a Collection</b>
</p>
<p /><pre class="code">
<strong><font color="#7F0055">&#60;cfscript&#62;</font></strong>
	post = transfer.get(<font color="#2A00FF">&#34;post.Post&#34;</font>,1);
	
	categories = post.getCategoryArray();
<strong><font color="#7F0055">&#60;/cfscript&#62;</font></strong>
</pre>

<p>That will return an array that contains one Category Transfer Object for each Category that exists for the given Post.
</p>
<p><b>Getting a Child</b>
</p><pre class="code">
<strong><font color="#7F0055">&#60;cfscript&#62;</font></strong>
	post = transfer.get(<font color="#2A00FF">&#34;post.Post&#34;</font>,1);
	
	category = post.getCategory(1);
<strong><font color="#7F0055">&#60;/cfscript&#62;</font></strong>
</pre>

<p>That will return a Category Transfer Object that is the first Child found in the Post&#39;s collection of Category. Note that this will throw an error if the child requested does not exist in the collection.
</p></p>




