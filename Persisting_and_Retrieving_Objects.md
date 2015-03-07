<h2>Persisting and Retrieving Objects</h2>

<a id="Creating_a_New_Object" name="Creating_a_New_Object"></a><h3>Creating a New Object</h3>

<a id="Transfer.new(class)" name="Transfer.new(class)"></a><h4>Transfer.new(class)</h4>
<p>(<a class="externallink" href="/web/20120428170827/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#new()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#new()">API</a>)
</p>
<p>This methods creates a new TransferObject, that has a default primary key. It has not been created in the database and is not stored in the persistent scope.
</p>
<p>Note that the class name is case sensitive.
</p>
<a id="Object_Retrieval" name="Object_Retrieval"></a><h3>Object Retrieval</h3>

<a id="Transfer.get(class%2C_key)" name="Transfer.get(class%2C_key)"></a><h4>Transfer.get(class, key)</h4>
<p>(<a class="externallink" href="/web/20120428170827/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#get()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#get()">API</a>)
</p>
<p>This will retrieve a TransferObject from the database and place it in the cache that the object is configured for, for future retrieval. More details on caching, can be found at <a href="wiki/Managing_the_Cache.cfm" id="w">Managing the Cache</a>
</p>
<p>If a object of the given key does not exist, it will return an new, empty instance of the class.
</p>
<p>Note that the class name is case sensitive.
</p>
<a id="Transfer.readByProperty(class%2C_property%2C_value)" name="Transfer.readByProperty(class%2C_property%2C_value)"></a><h4>Transfer.readByProperty(class, property, value)</h4>
<p>(<a class="externallink" href="/web/20120428170827/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#readByProperty()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#readByProperty()">API</a>)
</p>
<p>Retrieves a TransferObject of a given class by a property with a unique value.
</p>
<p>If the record does not exist a new, empty instance is returned.
</p>
<p>If the property value results in more than one result of the given class, an exception will be thrown.
</p>
<a id="Transfer.readByPropertyMap(class%2C_propertyMap)" name="Transfer.readByPropertyMap(class%2C_propertyMap)"></a><h4>Transfer.readByPropertyMap(class, propertyMap)</h4>
<p>(<a class="externallink" href="/web/20120428170827/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#readByPropertyMap()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#readByPropertyMap()">API</a>)
</p>
<p>Retrieves a TransferObject of a given class by a struct of values, where the struct key is the object property, and the value is the value to filter by.
</p>
<p>If the record does not exist a new, empty instance is returned.
</p>
<p>If the property value results in more than one result of the given class, an exception will be thrown.
</p>
<a id="Transfer.readByQuery(class%2C_query)" name="Transfer.readByQuery(class%2C_query)"></a><h4>Transfer.readByQuery(class, query)</h4>
<p>(<a class="externallink" href="/web/20120428170827/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#readByQuery()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#readByQuery()">API</a>)
</p>
<p>Retrieves a TransferObject of a given class by result of the TQL Query object that is passed to it.
</p>
<p>TQL Queries that are used for readByQuery() operations can either start with a <code>FROM</code> statement, or can return a single columned result, that is the value of the <i>id</i> you wish to get of the given class (e.g. <code>Select Post.IDPost from...</code>).
</p>
<p>It should be noted that TQL Query Objects are reused after they are executed, so they will lose their state after the readByQuery() operation.
</p>
<p>For information on TQL and the TQL Query object, see <a href="wiki/Transfer_Query_Language.cfm" id="w">Transfer Query Language</a>.
</p>
<p>If the record does not exist a new, empty instance is returned.
</p>
<p>If the TQL results in more than one result of the given class, an exception will be thrown.
</p>
<a id="Persisting_Objects" name="Persisting_Objects"></a><h3>Persisting Objects</h3>

<a id="Transfer.create(transferObject%2C_%5BuseTransaction%5D)" name="Transfer.create(transferObject%2C_%5BuseTransaction%5D)"></a><h4>Transfer.create(transferObject, [useTransaction])</h4>
<p>(<a class="externallink" href="/web/20120428170827/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#create()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#create()">API</a>)
</p>
<p>This method takes an object created by the method new() and inserts it into the database.
</p>
<p>If in the configuration the ID element has a <i>[@generate=&#39;true&#39;]</i> value, Transfer will generate the primary key. 
</p>
<p>If <i>[@generate=&#39;false&#39;]</i>, or there is no &#39;generate&#39; attribute, the database will attempt to retrieve the primary key value from the database. 
</p>
<p>If the ID is set() before the TransferObject is inserted, this will override both of these options, and Transfer will attempt to insert the data into the database under the set ID. 
</p>
<p>More details can be found in <a href="wiki/Primary_Key_Management.cfm" id="w">Primary Key Management</a>
</p>
<p>This also places this object inside the configured persistence scope of the class.
</p>
<p>If this object is referenced as a child of a onetomany collection, it will be added to its set parents collection when it is created.
</p>
<p>Any child objects that are added to a manytomany collection on this TransferObject has its links committed to the database.
</p>
<p>If the object has already been created, an exception will be thrown.
</p>
<p>If &#39;useTransaction&#39; is set to false, Transfer won&#39;t use it&#39;s internal cftransaction blocks. Defaults to true.  This option has been deprecated, in favour of the <a href="wiki/Transactions_and_Transfer.cfm" id="w">Transfer Transactions</a>, however can still be applicable in some scenarios.
</p>
<a id="Transfer.cascadeCreate(transferObject%2C_%5Bdepth%5D%2C_%5BuseTransaction%5D)" name="Transfer.cascadeCreate(transferObject%2C_%5Bdepth%5D%2C_%5BuseTransaction%5D)"></a><h4>Transfer.cascadeCreate(transferObject, [depth], [useTransaction])</h4>
<p>(<a class="externallink" href="/web/20120428170827/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#cascadeCreate()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#cascadeCreate()">API</a>)
</p>
<p>This method recursively cascades through <i>all</i> of the relationships the transferObject has, including both parents and children, and calls <a class="externallink" href="/web/20120428170827/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#create()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#create()">transfer.create()</a> on each TransferObject it finds.
</p>
<p>The depth argument tells the cascade function how many levels deep it should travel into relationships.  A value of 1 creates the current object only; 2 includes the immediate parents and children and so on.  By default, there is no limit.
</p>
<p>If &#39;useTransaction&#39; is set to false, Transfer won&#39;t use it&#39;s internal cftransaction blocks. Defaults to true.  This option has been deprecated, in favour of the <a href="wiki/Transactions_and_Transfer.cfm" id="w">Transfer Transactions</a>, however can still be applicable in some scenarios.
</p>
<a id="Transfer.update(transferObject%2C_%5BuseTransaction%5D)" name="Transfer.update(transferObject%2C_%5BuseTransaction%5D)"></a><h4>Transfer.update(transferObject, [useTransaction])</h4>
<p>(<a class="externallink" href="/web/20120428170827/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#update()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#update()">API</a>)
</p>
<p>This method updates the details of a TransferObject within the database, if the details of the object have been changed since it was last committed to the database.
</p>
<p>If this TransferObject is referenced as a child of a onetomany collection that is in a cache, if the parent of this object has changed, it will both be committed to the database, and the TransferObject will be moved from the collection of one parent object to another.
</p>
<p>If changes have been made to a collection of type manytomany on this TransferObject, children either removed or added, these changes are committed to the database at this stage.
</p>
<p>If &#39;useTransaction&#39; is set to false, Transfer won&#39;t use it&#39;s internal cftransaction blocks. Defaults to true.  This option has been deprecated, in favour of the <a href="wiki/Transactions_and_Transfer.cfm" id="w">Transfer Transactions</a>, however can still be applicable in some scenarios.
</p>
<a id="Transfer.cascadeUpdate(transferObject%2C_%5Bdepth%5D%2C_%5BuseTransaction%5D)" name="Transfer.cascadeUpdate(transferObject%2C_%5Bdepth%5D%2C_%5BuseTransaction%5D)"></a><h4>Transfer.cascadeUpdate(transferObject, [depth], [useTransaction])</h4>
<p>(<a class="externallink" href="/web/20120428170827/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#cascadeUpdate()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#cascadeUpdate()">API</a>)
</p>
<p>This method recursively cascades through <i>all</i> of the relationships the transferObject has, including both parents and children, and calls <a class="externallink" href="/web/20120428170827/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#update()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#update()">transfer.update()</a> on each TransferObject it finds.
</p>
<p>The depth argument tells the cascade function how many levels deep it should travel into relationships.  A value of 1 updates the current object only; 2 includes the immediate parents and children and so on.  By default, there is no limit.
</p>
<p>If &#39;useTransaction&#39; is set to false, Transfer won&#39;t use it&#39;s internal cftransaction blocks. Defaults to true.  This option has been deprecated, in favour of the <a href="wiki/Transactions_and_Transfer.cfm" id="w">Transfer Transactions</a>, however can still be applicable in some scenarios.
</p>
<a id="Transfer.save(transferObject%2C_%5BuseTransaction%5D)" name="Transfer.save(transferObject%2C_%5BuseTransaction%5D)"></a><h4>Transfer.save(transferObject, [useTransaction])</h4>
<p>(<a class="externallink" href="/web/20120428170827/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#save()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#save()">API</a>)
</p>
<p>If this TransferObject has yet to be created, it runs the create(transferObject) function, otherwise it runs the update(transferObject) function
</p>
<p>If &#39;useTransaction&#39; is set to false, Transfer won&#39;t use it&#39;s internal cftransaction blocks. Defaults to true.  This option has been deprecated, in favour of the <a href="wiki/Transactions_and_Transfer.cfm" id="w">Transfer Transactions</a>, however can still be applicable in some scenarios.
</p>
<a id="Transfer.cascadeSave(transferObject%2C_%5Bdepth%5D%2C_%5BuseTransaction%5D)" name="Transfer.cascadeSave(transferObject%2C_%5Bdepth%5D%2C_%5BuseTransaction%5D)"></a><h4>Transfer.cascadeSave(transferObject, [depth], [useTransaction])</h4>
<p>(<a class="externallink" href="/web/20120428170827/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#cascadeSave()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#cascadeSave()">API</a>)
</p>
<p>This method recursively cascades through <i>all</i> of the relationships the transferObject has, including both parents and children, and calls <a class="externallink" href="/web/20120428170827/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#save()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#save()">transfer.save()</a> on each TransferObject it finds.
</p>
<p>The depth argument tells the cascade function how many levels deep it should travel into relationships.  A value of 1 saves the current object object; 2 includes the immediate parents and children and so on.  By default, there is no limit.
</p>
<p>If &#39;useTransaction&#39; is set to false, Transfer won&#39;t use it&#39;s internal cftransaction blocks. Defaults to true.  This option has been deprecated, in favour of the <a href="wiki/Transactions_and_Transfer.cfm" id="w">Transfer Transactions</a>, however can still be applicable in some scenarios.
</p>
<a id="Deleting_Objects" name="Deleting_Objects"></a><h3>Deleting Objects</h3>


<a id="Transfer.delete(transferObject%2C_%5BuseTransaction%5D)" name="Transfer.delete(transferObject%2C_%5BuseTransaction%5D)"></a><h4>Transfer.delete(transferObject, [useTransaction])</h4>
<p>(<a class="externallink" href="/web/20120428170827/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#delete()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#delete()">API</a>)
</p>
<p>This will delete a TransferObject from the database and the persistence scope if it has been inserted into the database.
</p>
<p>If this TransferObject has a onetomany collection, it will set all its children to having no parent, and break a foreign key constraint, if it exists. This may cause an error, depending on your database model.
</p>
<p>If this TransferObject is a member of a onetomany collection, or a manytomany collection that is cached, it will be removed.
</p>
<p>If &#39;useTransaction&#39; is set to false, Transfer won&#39;t use it&#39;s internal cftransaction blocks. Defaults to true.  This option has been deprecated, in favour of the <a href="wiki/Transactions_and_Transfer.cfm" id="w">Transfer Transactions</a>, however can still be applicable in some scenarios.
</p>
<a id="Transfer.cascadeDelete(transferObject%2C_%5Bdepth%5D%2C_%5BuseTransaction%5D)" name="Transfer.cascadeDelete(transferObject%2C_%5Bdepth%5D%2C_%5BuseTransaction%5D)"></a><h4>Transfer.cascadeDelete(transferObject, [depth], [useTransaction])</h4>
<p>(<a class="externallink" href="/web/20120428170827/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#cascadeDelete()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#cascadeDelete()">API</a>)
</p>
<p>This method recursively cascades through <i>all</i> of the relationships the transferObject has, including both parents and children, and calls <a class="externallink" href="/web/20120428170827/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#delete()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#delete()">transfer.delete()</a> on each TransferObject it finds.
</p>
<p>The depth argument tells the cascade function how many levels deep it should travel into relationships.  A value of 1 deletes the current object only; 2 includes the immediate parents and children and so on.  By default, there is no limit.
</p>
<p>If &#39;useTransaction&#39; is set to false, Transfer won&#39;t use it&#39;s internal cftransaction blocks. Defaults to true.  This option has been deprecated, in favour of the <a href="wiki/Transactions_and_Transfer.cfm" id="w">Transfer Transactions</a>, however can still be applicable in some scenarios.</p></p>

