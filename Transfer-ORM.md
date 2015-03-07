Transfer is an Object Relational Mapper for ColdFusion.

**Transfer was updated by the community in late 2014** to fix bugs and a 1.3 version was released for people who still require Transfer in legacy projects.  Check out [[how to migrate to Transfer 1.3|Migrating-to-Transfer-1.3]].

It's main focus is to automate the repetitive tasks of creating the SQL and custom CFCs that are often required when developing an Object Oriented ColdFusion application.

Through a central configuration file Transfer knows how to generate objects, and how to manage them and their relationships back to the database, without you having to write any of the SQL or write the CFCs by hand. 

Please note, due to the fact that Transfer is not actively developed anymore. This is just a static HTML copy of the original Wiki for archive purposes.


==Getting Started==

<p>Getting started with Transfer is relatively straight forward, and there are a lot of resources available to get you going. 
</p>
<p><a href="wiki/Overview.cfm" id="w">Overview</a>
</p>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Developer_Requirements.cfm" id="w">Developer Requirements</a>
</p>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Supported_Systems.cfm" id="w">Supported Systems</a>
</p>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Installation_and_Updating.cfm" id="w">Installation and Updating</a>
</p>
<a id="Development_Guides" name="Development_Guides"></a><h3>Development Guides</h3>

<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Custom_Methods.cfm" id="w">Custom Methods</a>
</p>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Persisting_and_Retrieving_Objects.cfm" id="w">Persisting and Retrieving Objects</a>
</p>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Primary_Key_Management.cfm" id="w">Primary Key Management</a>
</p>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Using_Composite_Keys.cfm" id="w">Using Composite Keys</a>
</p>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Managing_Relationships_and_Compositions.cfm" id="w">Managing Relationships and Compositions</a>
</p>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Retrieving_Query_Lists.cfm" id="w">Retrieving Query Lists</a>
</p>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Handling_Null_Values.cfm" id="w">Handling Null Values</a>
</p>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Using_Lazy_Loading.cfm" id="w">Using Lazy Loading</a>
</p>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Using_TransferObject_Proxies.cfm" id="w">Using TransferObject Proxies</a>
</p>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Writing_Decorators.cfm" id="w">Writing Decorators</a>
</p>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Using_Clone.cfm" id="w">Using Clone()</a>
</p>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Using_the_Transfer_Event_Model.cfm" id="w">Using the Transfer Event Model</a>
</p>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Managing_the_Cache.cfm" id="w">Managing the Cache</a>
</p>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Transactions_and_Transfer.cfm" id="w">Transactions and Transfer</a>
</p>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Code_Generation_Tools.cfm" id="w">Code Generation Tools</a>
</p>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Integrating_Transfer_and_Flex.cfm" id="w">Integrating Transfer and Flex</a>
</p>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Presentation_Recordings.cfm" id="w">Presentation Recordings</a>
</p>
<p><a href="wiki/Tutorials.cfm" id="w">Tutorials</a>
</p>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Example_Code.cfm" id="w">Example Code</a>
</p>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Third_Party_Tools.cfm" id="w">Third Party Tools</a>
</p>
<p><a href="wiki/FAQ.cfm" id="w">FAQ</a>
</p>
<a id="How-To_Guides" name="How-To_Guides"></a><h3>How-To Guides</h3>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/How_to_Encrypt_User_Passwords_Using_a_Decorator.cfm" id="w">How to Encrypt User Passwords Using a Decorator</a>
</p>
<a id="Reference_Guides" name="Reference_Guides"></a><h3>Reference Guides</h3>

<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Datasource_Configuration_File.cfm" id="w">Datasource Configuration File</a>
</p>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Transfer_Configuration_File.cfm" id="w">Transfer Configuration File</a>
</p>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Generated_Methods.cfm" id="w">Generated Methods</a>
</p>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Default_Property_Values.cfm" id="w">Default Property Values</a>
</p>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Transfer_Query_Language.cfm" id="w">Transfer Query Language</a>
</p>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/Cache_Monitor.cfm" id="w">Cache Monitor</a>
</p>
<p><a class="externallink" href="/web/20130323063602/http://docs.transfer-orm.com/html/transferapi/" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/">Transfer CFC API</a>
</p>
<p><a class="externallink" href="/web/20130323063602/http://docs.transfer-orm.com/html/objectcacheapi/" rel="nofollow" title="http://docs.transfer-orm.com/html/objectcacheapi/">ObjectCache Java API</a>
</p>
<p><a class="externallink" href="/web/20130323063602/http://docs.transfer-orm.com/html/tqlapi/" rel="nofollow" title="http://docs.transfer-orm.com/html/tqlapi/">ANTLR TQL Parser Java API</a>
</p>
<p><a href="/web/20130323063602/http://docs.transfer-orm.com/wiki/API_Archive.cfm" id="w">API Archive</a>
</p>



