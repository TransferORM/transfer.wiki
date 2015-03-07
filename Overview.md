<h2>Overview</h2>

<p>Welcome to Transfer ORM!
</p>
<p>When developing an Object Oriented web based application, it is normal to have a database with relational tables and a series of objects that represent that data. Often, the amount of time and effort it takes to manually map these objects back and forth from a database is large, and can be very costly. 
</p>
<p>Object Relational Mappers (ORM) were developed to cut down the amount of time this process takes, and automate the translation between a relational database and an Object Oriented system. 
</p>
<p>Transfer ORM&#39;s main focus is to automate the repetitive tasks of creating the SQL and custom CFCs that are often required when developing a ColdFusion application. Through a central configuration file Transfer knows how to generate objects, and how to manage them and their relationships back to the database.
</p>
<p>So what does all that mean?
</p>
<a id="Generating_Objects" name="Generating_Objects"></a><h3>Generating Objects</h3>

<p>First and foremost, Transfer generates TransferObjects for you according to the <i>object</i> elements that are set up in the <a href="Transfer_Configuration_File" id="w">Transfer Configuration File</a>. The <i>objectDefinitions</i> element allow you to map the objects in your application to tables in your relational database.  
</p>
<p>In addition to simple objects mapped to single tables, you can map composed objects to tables with <i>OneToMany</i>, <i>ManyToOne</i>, or <i>ManyToMany</i> relationships. The composed TransferObjects are generated for you.
</p> 
<p>For instance, if you have an object definition in your transfer configuration file that looks like this:
</p>
<p><code /></p>
<pre>
&#60;object name=&#34;Subscriber&#34; table=&#34;tblSubscriber&#34;&#62;
    &#60;id name=&#34;subscriberId&#34; type=&#34;UUID&#34; generate=&#34;true&#34; /&#62;
    &#60;property name=&#34;firstname&#34; type=&#34;string&#34; /&#62;
  ....
&#60;/object&#62;
</pre>

<p>Then to create a new instance of a Subscriber, you&#39;d simply call a method on the TransferFactory, passing in the <i>name</i> attribute of the object as defined above, like this:
</p>
<p><code /></p>
<pre>
newSubscriber = getTransfer().new(&#34;Subscriber&#34;);
</pre>

<p>Just to make it clear, you would not have to write a Subscriber.cfc, you&#39;d only need to create a simple object configuration as above.
</p>

<ul>
<li>In these examples, getTransfer() returns an instance of the TransferFactory. The TransferFactory (transfer.TransferFactory), should be instantiated as a singleton in your application at application startup. You can use ColdSpring to do that for you. An example of the configuration is given in the FAQ.
</li></ul>
 
<p>The generated TransferObjects have a wide variety of methods you can use, depending on their configuration, including getters and setters for all properties of the object, and a whole bunch of other useful stuff. See the documentation for details.
</p>
<a id="Custom_Code" name="Custom_Code"></a><h3>Custom Code</h3>
<p><i>And if that ain&#39;t enough</i>, and you need to add custom methods to a TransferObject, you can do so in 2 ways. Either you can use the function tag in the transfer configuration file OR you can use a <i>decorator</i>, which you can specify in the transfer configuration file like so:
</p>
<p><code /></p>
<pre>
&#60;object name=&#34;Subscriber&#34; table=&#34;tblSubscriber&#34; decorator=&#34;path.to.SubscriberDecorator&#34;&#62;
</pre>

<p>Any method added to the SubscriberDecorator in this case becomes available to Subscriber. So if for instance you needed a method that returned the full name of a Subscriber, you could add this to your SubscriberDecorator: 
</p>
<p><code /></p>
<pre>
&#60;cffunction name=&#34;getFullName&#34;&#62;
    &#60;cfreturn getfirstName() & &#34; &#34; & getlastName() /&#62;
&#60;/cffunction&#62; 
</pre>

<p>And call it like so
</p>
<p><code /></p>
<pre>
fullName = Subscriber.getFullName();
</pre>

<a id="CRUD" name="CRUD"></a><h3>CRUD</h3>

<p>In addition to generating TransferObjects, Transfer <i>very</i> conveniently handles <b>c</b>reate, <b>r</b>ead, <b>u</b>pdate and <b>d</b>elete operations between your TransferObjects and your database for you. Create is shown above already. 
</p>
<p>To get an existing Subscriber from the database and populate the Subscriber TransferObject:
</p>
<p><code /></p>
<pre>
Subscriber = getTransfer().get(&#34;Subscriber&#34;, subscriberId); 
</pre>

<p>To persist a TransferObject, all you need to do is pass your TransferObject to the TransferFactory, like this:
</p>
<p><code /></p>
<pre>
getTransfer().save(Subscriber);
</pre>

<p>To delete a Subscriber from the database, 
</p>
<p><code /></p>
<pre>
getTransfer().delete(Subscriber); 
</pre>

<a id="List_Queries" name="List_Queries"></a><h3>List Queries</h3>

<p>If that weren&#39;t enough, Transfer also generates list queries for you. There are a variety <a href="Persisting_and_Retrieving_Objects" id="w">list methods</a>, but as an example, to get a list of Subscribers ordered by date, you&#39;d simply call the list method on the TransferFactory like so:
</p>
<p><code /></p>
<pre>
getTransfer().list(&#34;Subscriber&#34;, &#34;dateSubscribed&#34;); 
</pre>

<a id="Caching" name="Caching"></a><h3>Caching</h3>

<p>Transfer also provides, <i>believe it or not</i>, an extensive, highly configurable <a href="Managing_the_Cache" id="w">caching system</a> that stores TransferObjects in memory so you don&#39;t have to fetch them from the database each time you need them. You can configure the cache to your heart&#39;s content within the objectCache section of the transfer configuration file. For example, this setting would cache Subscriber objects for the duration of a session:
</p>
<p><code /></p>
<pre>
&#60;cache class=&#34;Subscriber&#34;&#62;
   &#60;scope type=&#34;session&#34;/&#62;
&#60;/cache&#62;
</pre>

<p>The cache is automatically synchronized with the database when you save() TransferObjects. Note that by default, Transfer&#39;s cache is configured to store objects in memory indefinitely. The cache automatically discards TransferObjects when the underlying Java engine requests memory to be freed, to ensure that the server&#39;s memory is not over run, and that the cache doesn&#39;t become a memory leak.
</p>
<p>There are a group of methods you can use with Transfer&#39;s caching system, mainly to discard TransferObjects from the cache or recycle TransferObjects. See the  <a href="Managing_the_Cache" id="w">documentation</a> for details 
</p>
<a id="Events" name="Events"></a><h3>Events</h3>

<p>Transfer also provides ... yes, there is <i>still more</i> ... an <a href="Using_the_Transfer_Event_Model" id="w">event model</a> that can be taken advantage of to notify other CFC&#39;s of updates, creates, deletes and new TransferObjects being created.
</p>
<p>This can be used to clear query caches when data has been changed.  For example, to clear the ColdFusion query cache after an update, I would write this sort of method on my an Observer of the Transfer Events:
</p>
<p><code /></p>
<pre>
&#60;cffunction name=&#34;actionAfterUpdateTransferEvent&#34; hint=&#34;Actions a Delete transfer Event&#34; access=&#34;public&#34; returntype=&#34;void&#34; output=&#34;false&#34;&#62;
    &#60;cfargument name=&#34;event&#34; hint=&#34;The event object&#34; type=&#34;transfer.com.events.TransferEvent&#34; required=&#34;Yes&#34;&#62;
    &#60;cfobjectcache action = &#34;clear&#34;&#62;
&#60;/cffunction&#62;
</pre>

<p>Now every time an object is updated, the ColdFusion query cache is cleared.  
</p>
<a id="Transfer_Query_Language" name="Transfer_Query_Language"></a><h3>Transfer Query Language</h3>

<p>There is also a scripting language that allows you to perform database queries based on the information and naming scheme that you set up in your transfer configuration file called <b>T</b>ransfer <b>Q</b>uery <b>L</b>anguage (<a href="Transfer_Query_Language" id="w">TQL</a>).  TQL is very similar to SQL, however since Transfer already knows about the relationships in your system, you don&#39;t have to write as much code to perform complicated queries against your database.
</p>
<p>For example,  if we wanted to perform a query to list all Posts in my Blog System, with their Author, and all the Categories they belonged to, ordered by the post date we would write this is TQL:
</p>
<p><code /></p>
<pre>
&#60;cfsavecontent variable=&#34;tql&#34;&#62;
    from
    post.Post as Post
        join system.Category
            join user.User
    order by
        Post.dateTime desc
&#60;/cfsavecontent&#62;
</pre>

<p>And then we would create a Transfer Query Object by passing the TQL to transfer.createQuery(), and then create the actual query we need by passing the Transfer Query Object to transfer.listByQuery(), as in the example below.
</p>
<p><code /></p>
<pre>
&#60;cfscript&#62;
    query = transfer.createQuery(tql);
    qPosts = transfer.listByQuery(query);
&#60;/cfscript&#62;
</pre>

<p>Since Transfer already has the relationships between the Post, Category and User, it can intelligently create the SQL joins for you!  Saving you even more time!
</p>
<p>There&#39;s another Database Management Method you can use with TQL besides transfer.listByQuery(), and that&#39;s transfer.readByQuery(). readByQuery returns a Transfer Object, whereas listByQuery() returns a query. readByQuery() requires TQL that will return only &#34;one row&#34; - if more than one row is returned, an exception is thrown - and it also requires that you specify the class, like all the other readBy* methods.
</p>
<p>Basically, readByQuery() is a way to create a Transfer Object when you don&#39;t want to use the primary key, but specify some other condition that will return only one record.
</p>
<p>For more information on these Transfer methods, see <a href="Persisting_and_Retrieving_Objects" id="w">Persisting and Retrieving Objects</a>.
</p>

