<p>This configuration file defines the packages and objects that are created and produced by Transfer.
</p>
<p>The xml schema file can be found at: <a class="externallink" href="/web/20120330153327/http://www.transfer-orm.com/transfer/resources/xsd/transfer.xsd" rel="nofollow" title="http://www.transfer-orm.com/transfer/resources/xsd/transfer.xsd">/transfer/resources/xsd/transfer.xsd</a>.
</p>
<p>It is <b>highly recommended</b> that when creating a new transfer xml file, you validate your xml against this xml schema.
</p>
<p>Items in <i>italics</i> denoted an element attribute.
</p>
<a id="Elements" name="Elements"></a><h3>Elements</h3>

<p />
<ul>


<li>
              <span id="transfer" />
               <b>transfer</b><br/>
	Top level element for the xml file.
	
<ul>

		
<li>
		<span id="includes" />
		<b>includes</b> (optional)<br/>
		Configure any include files that are used in the configuration of Transfer
			
<ul>

				
<li>
					<b>include</b><br/>
					This is an include of a Transfer configuration file.<br/>
					<i>path</i> The relative path from your application root to the include file.<br/>
					<i>overwrite (optional)</i> Whether or not to overwrite the previous configurations.  Defaults to &#39;false&#39;.
				</li>					
			
</ul>
                       </li>
		
<li>
			 <span id="objectCache" />
			<b>objectCache</b> (optional) <br/>

			Configure the settings for all object caching parameters.  If this is not set, the default values are used. More details on caching can be found at <a href="wiki/Managing_the_Cache.cfm" id="w">Managing the Cache</a>
			
<ul>

				
<li><b>scopes</b> (optional)
					Defines the keys that Transfer stores it&#39;s caching when using caching in shared scopes.
					If this is not set, the default values are used.
					
<ul>

						
<li>
							<b>application</b> (optional) <br/>
							The scope key for &#39;application&#39; cached objects, if not set, all caching is done under the &#39;application.transfer&#39; scope.
							<br/>
							<i>key</i> The key to set the cache under, e.g. &#39;transfer&#39;
						</li>
						
<li>
							<b>session</b> (optional) <br/>
							The scope key for &#39;session&#39;, and cached objects, if not set, all caching is done under the &#39;session.transfer&#39; scope.
							This also applies to &#39;transaction&#39; scoped objects, as these caches share these scopes.
							<br/>

							<i>key</i> The key to set the cache under, e.g. &#39;transfer&#39;								
						</li>
						
<li>
							<b>request</b> (optional) <br/>
							The scope key for &#39;request&#39; cached objects, if not set, all caching is done under the &#39;request.transfer&#39; scope.
							<br/>
							<i>key</i> The key to set the cache under, e.g. &#39;transfer&#39;
						</li>

						
<li>
							<b>server</b> (optional) <br/>
							The scope key for &#39;server&#39; cached objects, if not set, all caching is done under the &#39;server.transfer&#39; scope.
							<br/>
							<i>key</i> The key to set the cache under, e.g. &#39;transfer&#39;
						</li>																					
					
</ul>
				</li>

				
<li>
					<b>defaultcache</b> (optional) <br/>
					This sets the default values for caching of objects within Transfer.  If this is not set, the default values are used.
					
<ul>

						
<li>
							<b>maxobjects</b> (optional) <br/>
							The maximum number of objects to store for any one Object class.  
							<br/>
							<i>value</i> The number of TransferObjects to cache, defaults to unlimited (0).
						</li>
						
<li>
							<b>maxminutespersisted</b> (optional) <br/>
							The maximum number of minutes to store any TransferObject of a given class. 
							<br/>
							<i>value</i> The number of minutes to cache, defaults to unlimited (0).
						</li>
						
<li>
							<b>accessedminutestimeout</b> (optional) <br/>
							The number of minutes in which a TransferObject will timeout in, if it has not been accessed. 
							<br/>
							<i>value</i> Number of minutes until cache timeout, defaults to having no effect (0).
						</li>
						
<li>
							<b>scope</b> (optional) <br/>
							The scope to store all TransferObjects under. Details on the types of caching available can found at <a href="wiki/Managing_the_Cache.cfm" id="w">Managing the Cache</a>
							<br/>

							<i>type</i> &#39;instance&#39;, &#39;application&#39;, &#39;session&#39;, &#39;request&#39;, &#39;transaction&#39;, &#39;server&#39;, &#39;none&#39;.  Defaults to &#39;instance&#39;
						</li>
					
</ul>
				</li>
				
<li>
					<b>cache</b> (optional) <br/>
					<i>class</i> The class to set the caching settings for<br/>

					This overwrites the default settings for caching for a specific class
					
<ul>

						
<li>
							<b>maxobjects</b> (optional) <br/>
							The maximum number of objects to store for this class.  
							<br/>
							<i>value</i> The number to cache, defaults to unlimited (0).
						</li>

						
<li>
							<b>maxminutespersisted</b> (optional) <br/>
							The maximum number of minutes to store TransferObjects of this class. 
							<br/>
							<i>value</i> The number of minutes to cache, defaults to unlimited (0).
						</li>
						
<li>
							<b>accessedminutestimeout</b> (optional) <br/>
							The number of minutes in which a TransferObject will timeout in, if it has not been accessed. 
							<br/>
							<i>value</i> Number of minutes until cache timeout, defaults to having no effect (0).
						</li>
						
<li>
							<b>scope</b> (optional) <br/>
							The scope to store TransferObjects of this class under. Details on the types of caching available can found at <a href="wiki/Managing_the_Cache.cfm" id="w">Managing the Cache</a>.
							<br/>
							<i>type</i> &#39;instance&#39;, &#39;application&#39;, &#39;session&#39;, &#39;request&#39;, &#39;transaction&#39;, &#39;server&#39;, &#39;none&#39;.  Defaults to &#39;instance&#39;
						</li>
					
</ul>						
				</li>

			
</ul>
		</li>
		
<li>
			<span id="nullValues" />
			<b>nullValues</b> (optional) <br/>
			Configure the default null values for properties
			
<ul>

				
<li>
					<b>string</b><br/>
					The default null value for all string types.<br/>
					<i>value</i> The null value to use. Defaults to &#34;&#34;.
				</li>
				
<li>
					<b>numeric</b><br/>
					The default null value for all numeric types.<br/>

					<i>value</i> The null value to use. Defaults to 0.
				</li>
				
<li>
					<b>date</b><br/>
					The default null value for all date types.<br/>
					<i>value</i> The null value to use. Defaults to 1/1/100.
				</li>

				
<li>
					<b>boolean</b><br/>
					The default null value for all boolean types.<br/>
					<i>value</i> The null value to use. Defaults to &#39;false&#39;.
				</li>
				
<li>
					<b>UUID</b><br/>

					The default null value for all UUID types.<br/>
					<i>value</i> The null value to use. Defaults to &#39;00000000-0000-0000-0000000000000000&#39;.
				</li>
				
<li>
					<b>GUID</b><br/>
					The default null value for all GUID types.<br/>
					<i>value</i> The null value to use. Defaults to &#39;00000000-0000-0000-0000-000000000000&#39;.
				</li>																													
                                       
<li>
                                       <b>binary</b><br/>
                                       The default null value for all binary types. <br/>
                                       <i>value</i> The null value to use (Whatever is written here is converted to a Java byte array). Defaults to empty byte array.
                                       </li>
			
</ul>

		</li>
		
<li>
			
			<b>objectDefinitions</b><br/>
			All the Object definitions
			
<ul>

				
<li>
					<b>package</b>
					<br/>
					Organisational element to store various objects of similar aspect together. e.g. a &#39;user&#39; package.
					<br/>
					<i>name</i> The name of the package
					
<ul>

						
<li>
							<b>object</b> <br/>
							Package can contain multiple object elements
						</li>

						
<li>
							<b>package</b><br/>
							Package can contain multiple package elements
						</li>
					
</ul>
				</li>
				
<li>
					<b>object</b><br/>
					A class definition for a <a class="externallink" href="/web/20120330153327/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferObject.html">transfer.com.TransferObject</a>
					to be 
					manufactured into a bean that represents a record in the set
					database table.
					<br/>
					<i>name</i> The name of the TransferObject, e.g. &#39;User&#39;.
					<br/>
					<i>table (optional)</i> The database table that the TransferObject refers to, e.g. &#39;tbl_User&#39;. 
					Defaults to the value of @name
					<br/>
					<i>decorator (optional)</i>
					The value of a ColdFusion component that extends <a class="externallink" href="/web/20120330153327/http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferDecorator.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/TransferDecorator.html">transfer.com.TransferDecorator</a> and will
					decorate the generated TransferObject.  Details on Decorators can be found at <a href="wiki/Writing_Decorators.cfm" id="w">Writing Decorators</a>
					<br/>
					<i>sequence (optional)</i> Specifically for Oracle and PostGreSQL support.  This is the
					name of the sequence that corresponds with this object&#39;s table.  Defaults to the value of @table + &#39;_seq&#39;
					<br/>						
					<i>tablealias (optional)</i>
					This is an table alias that will be used for get() operations in Transfer. This is usually most useful for Oracle when the generated alias is over 30 characters.
					
<ul>

						
<li>
                                 				<span id="id" />
							<b>id</b><br/>
							This is the definition of the primary key as set in the database.<br/>
							This results in getter and setter functions
							on the TransferObject.
							Details on all these methods can be found at
                                                               <a href="wiki/Generated_Methods.cfm#Id" id="w">Generated Methods</a>.<br/>
							There can only be one ID declaration, but either &#39;id&#39; or &#39;compositeid&#39; must be present.
							<br/>
							<i>name</i> The name of the ID, e.g. &#39;IDUser&#39;
							<br/>
							<i>type</i>
							The typing of the primary key, either numeric, string, date, boolean, UUID, GUID, binary.
							<br/>
							<i>column (optional)</i>
							The primary key column on the table of this TransferObject. e.g. &#39;IDUser&#39;.
							Defaults to the value of @name.
							<br/>
							<i>generate (optional)</i> If this is set to true, Transfer will generate the primary key when the record is inserted into the database. Otherwise it will assume that the primary key is automatically generated by the database.  Transfer currently supports generating numeric, UUID, and GUID IDs.  Defaults to false.
						</li>
						
<li>
                                 				<span id="compositeid" />
							<b>compositeid</b><br/>
							A composite key declaration, which contains any combination of foreign key relationships and/or property values.
							This results in a &#39;getCompositeID()&#39; function on the TransferObject. Details on all these methods can be found at <a href="wiki/Generated_Methods.cfm#Compositeid" id="w">Generated Methods</a>.
							There can only be one compositeid declaration, but either &#39;id&#39; or &#39;compositeid&#39; must be present.
							
<ul>

								
<li>
									<b>property (optional)</b><br/>
									The property to use in this composite id. The &#39;property&#39; element can be used more than once.<br/>
									<i>name</i> The name attribute matches the name attribute of a configured property within the object.
								</li>
								
<li>
									<b>manytoone (optional)</b><br/>
									The manytoone relationship to use in this composite id. This represents the usage of a foreign key in the composite id.
									The &#39;manytoone&#39; element can be used more than once.<br/>
									<i>name</i> The name attribute matches the name element of a configured manytone element within the object. 
								</li>
								
<li>
									<b>parentonetomany (optional)</b><br/>
									The parent onetomany relationship to use in this composite id. This represents the usage of a foreign key in the composite id.
									The &#39;parentonetomany&#39; element can be used more than once.<br/>
									<i>class</i> The name attribute matches the name element of a configured manytone element within the object.
								</li>
							
</ul>
						</li> 
						
<li>
                                 				<span id="property" />
							<b>property</b><br/>
							A single property on the TransferObject.<br/>
							This results in getter and setter functions
							on the TransferObject.
							Details on these methods can be found at
                                                               <a href="wiki/Generated_Methods.cfm#Property" id="w">Generated Methods</a>
							.<br/>
							Default values for these properties can be found in <a href="wiki/Default_Property_Values.cfm" id="w">Default Property Values</a><br/>
							TransferObjects can have multiple property declarations.
							<br/>
							<i>name</i> The name of the property, e.g. &#39;Name&#39;
							<br/>
							<i>type</i>
							The type of the property. Either numeric, string, date, boolean, UUID, GUID, binary.
							<br/>
							<i>column (optional)</i>
							The column on the table this property refers to, e.g. &#39;user_Name&#39;. Defaults to the value of @name
							<br/>
							<i>set (optional)</i>
							If this is set to &#39;false&#39; the setter function has a scope of private. Defaults
							to &#39;true&#39;.
							<br/>
							<i>nullable (optional)</i>
							Defines whether or not values from this property can be inserted into the database as NULL values.
							<br/>
							<i>nullvalue (optional)</i>
							Overrides the default null value for this property. Only relevant if @nullable=&#39;true&#39;.
							<br/>
							<i>ignore-insert (optional)</i>
								Will ignore this property when performing an insert of this object into its table.
							<br/>
							<i>refresh-insert (optional)</i>
								This will query the database for the value of this column and refresh its state
								after an insert.
							<br/>
							<i>ignore-update (optional)</i>
								Will ignore this property when performing an update of this object into its table.
							<br/>
							<i>refresh-update (optional)</i>
								This will query the database for the value of this column and refresh its state
								after an update.								
						</li>

						
<li>
                                                              <span id="manytoone" />
							<b>manytoone</b>
							<br/>
							This defines a relationship when many of a this object&#39;s table records
							link directly to one of another tables. e.g. &#39;tbl_User.lnkIDPermission = tbl_Permission.IDPermission&#39;.<br/>
							It creates getter and setter functions on the TransferObject that get and set 
							the composite TransferObject.  Details on these methods can be found at <a href="wiki/Generated_Methods.cfm#Manytoone" id="w">Generated Methods</a>.<br/>
							TransferObjects can have multiple manytoone declarations.
                                                               <div class="cbox_messagebox_warning"><p class="cbox_messagebox">You can only have one manytoone or oneotomany definition for each foreign key. You may also not share a foreign key used in a manytoone with a &#60;property&#62; definition</p></div>
							<i>name</i>
							The name of this relationship, e.g. &#39;Permission&#39;.
							<br/>
							<i>lazy (optional)</i>
							If this is set to &#39;true&#39;, the manytoone composition will only be loaded when requested.
							This defaults to &#39;false&#39;.  For more information, see <a href="wiki/Using_Lazy_Loading.cfm" id="w">Using Lazy Loading</a>.
                                                               <br/>
                                                               <i>proxied (optional)</i>
							If this is set to &#39;true&#39;, only a proxy of the TransferObject will be loaded, rather than the full object data, for each TransferObject.
							Default is &#39;false&#39;.  For more information, see <a href="wiki/Using_TransferObject_Proxies.cfm" id="w">Using TransferObject Proxies</a>.
							
<ul>

								
<li>
									<b>link</b><br/>
									Defines what other TransferObject the composition is made up of.
									<br/>
									<i>to</i>
									The class name of the TransferObject this links to, e.g. &#39;user.Permission&#39;.
									<br/>
									<i>column</i>
									The column on the parent TranferObject table that is the foreign key to the composite child, 
									e.g. &#39;lnkIDPermission&#39;.
								</li>
							
</ul>

						</li>
						
<li>
                                                              <span id="onetomany" />
							<b>onetomany</b><br/>
							This defines a relationship where one of this object&#39;s table records corresponds 
							to many of another tables records. e.g. &#39;tbl_User.IDUser = tbl_Post.lnkIDUser&#39;.<br/>
							This creates several methods on the parent and child TransferObjects, dependent on the set
							collection type. 
							Details on all these methods can be found at <a href="wiki/Generated_Methods.cfm#Onetomany" id="w">Generated Methods</a>.<br/>
							TransferObjects can have multiple one to many declarations.
                                                               <div class="cbox_messagebox_warning"><p class="cbox_messagebox">You can only have one oneotomany or manytoone definition for each foreign key. You may also not share a foreign key used in a manytoone with a &#60;property&#62; definition</p></div>
							<i>name</i>
							The name of this collection, e.g. &#39;Permission&#39;.
							<br/>
							<i>lazy (optional)</i>
							If this is set to &#39;true&#39;, the onetomany composition will only be loaded when requested.
							This defaults to &#39;false&##39;.  For more information, see <a href="wiki/Using_Lazy_Loading.cfm" id="w">Using Lazy Loading</a>.
                                                               <br/>
                                                               <i>proxied (optional)</i>
							If this is set to &#39;true&#39;, only a collection of proxies of the TransferObject will be loaded, rather than the full object data, for each TransferObject.
							Default is &#39;false&#39;.  For more information, see <a href="wiki/Using_TransferObject_Proxies.cfm" id="w">Using TransferObject Proxies</a>.							
							
<ul>

								
<li>
									<b>link</b><br/>
									Defines the TransferObject the composition is made up of.
									<br/>
									<i>to</i>
									The class name of the TransferObject this links to, e.g. &#39;user.Permission&#39;.
									<br/>
									<i>column</i>
									The column on the child TranferObject table that is the foreign key to the parent, 
									e.g. &#39;lnkIDUser&#39;.
								</li>
								
<li>

									<b>collection</b><br/>
									This element sets the details of the type of collection of TransferObject
									that is added to the parent.
									<br/>
									<i>type</i> Either &#39;struct&#39; or &#39;array&#39;. If &#39;struct&#39; is selected, a structure is
									used to manage the composite TransferObjects, whereas an array is used when the type 
									is set to &#39;array&#39;.
									
<ul>

										
<li>
											<b>condition</b> (Optional) Used to place a filtering condition on the 
											child elements that are retrieved from the database.
											<br/>

											<i>property (optional)</i>
											The property on the child object to filter by.
											<br/>
											<i>value (required if property has a value)</i>
											The value of the property to filter by.
											<br/>
											<i>where (required if property/value is not set)</i>
											The SQL statement to filter the child object by. 
											Child properties enclosed with &#39;{}&#39; will be resolved to their column names.
										</li>

										
<li>
											<b>key</b> (if <i>collection[@type]</i> = &#39;struct&#39;)<br/>
											The property to be used in the key when adding and retrieving
											items from parent. This property much have a unique value.
											<br/>
											<i>property</i> The name of the property on the child TransferObject
											to be used as the key, 									
											e.g. &#39;permissionName&#39;.
										</li>

										
<li>
											<b>order</b> (optional if <i>collection[@type]</i> = &#39;array&#39;)<br/>
											The order in which to sort the collection.
											<br/>
											<i>property</i> The name of the property on the child TransferObject
											to sort the array by.
											<br/>

											<i>order</i> The order to sort by, either &#39;asc&#39; or &#39;desc&#39;.
										</li>
									
</ul>
								</li>
							
</ul>
						</li>
						
<li>
                                                              <span id="manytomany" />
							<b>manytomany</b><br/>
							This defines a relationship where many of this object&#39;s table records corresponds
							to many of another tables.  This is normally accomplished at a database level by
							use of an intermediary linking table.
							e.g. 
							&#39;tbl_User.IDUser = lnk_UserPermssion.lnkIDUser
							AND
							lnk_UserPermission.lnkIDPermission = tbl_Permission.IDPermission&#39;.<br/>
							This creates several methods on the parent TransferObject, dependent on the set
							collection type. 
							Details on all these methods can be found at
							<a href="wiki/Generated_Methods.cfm#Manytomany" id="w">Generated Methods</a>.<br/>
							TransferObjects can have multiple manytomany declarations.
                                                               <div class="cbox_messagebox_warning"><p class="cbox_messagebox">You can only have one manytomany definition for each linking table. Bi-directional manytomany is not yet supported.</p></div>
							<i>name</i>
							The name of this collection, e.g. &#39;Permission&#39;.
							<br/>
							<i>table</i>
							The name of the intermediary table that creates the many to many relationship. 
							e.g. &#39;lnk_UserPermission&#39;
							<br/>
							<i>lazy (optional)</i>
							If this is set to &#39;true&#39;, the manytomany composition will only be loaded when requested.
							This defaults to &#39;false&#39;.  For more information, see <a href="wiki/Using_Lazy_Loading.cfm" id="w">Using Lazy Loading</a>.
                                                               <br/>
                                                               <i>proxied (optional)</i>
							If this is set to &#39;true&#39;, only a collection of proxies of the TransferObject will be loaded, rather than the full object data, for each TransferObject.
							Default is &#39;false&#39;.  For more information, see <a href="wiki/Using_TransferObject_Proxies.cfm" id="w">Using TransferObject Proxies</a>.
							<br/>
							<i>tablealias (optional)</i>
							This is an table alias that will be used for get() operations in Transfer. This is usually most useful for Oracle when the generated alias is over 30 characters.								
							
<ul>

								
<li>
									<b>link</b><br/>

									The first link specifies the connection information for the 
									intermediary table to the parent table.
									<br/>
									<i>to</i>
									This first link MUST be the same class name as the Parent TransferObject. e.g. &#39;user.User&#39;
									<br/>
									<i>column</i>
									This is the column on the intermediary table that is the foreign key
									to the parent TransferObject&#39;s table, e.g. &#39;lnkIDUser&#39;
								</li>
								
<li>

									<b>link</b><br/>
									The second link defines the TransferObject the composition is made up of.
									<br/>
									<i>to</i>
									This second link is the class name to the child TransferObject, e.g. &#39;user.Permission&#39;.
									<br/>
									<i>column</i>
									This is the column on the intermediary table that is the foreign key
									to the child TransferObject&#39;s table, e.g. &#39;lnkIDPermission&#39;				
								</li>

								
<li>
									<b>collection</b><br/>
									This element sets the details of the type of collection of TransferObject
									that is added to the parent.
									<br/>
									<i>type</i> Either &#39;struct&#39; or &#39;array&#39;. If &#39;struct&#39; is selected, a structure is
									used to manage the composite TransferObjects, whereas an array is used when the type 
									is set to &#39;array&#39;.
									
<ul>

										
<li>
											<b>condition</b> (Optional) Used to place a filtering condition on the 
											child elements that are retrieved from the database.
											<br/>

											<i>property (optional)</i>
											The property on the child object to filter by.
											<br/>
											<i>value (required if property has a value)</i>
											The value of the property to filter by.
											<br/>
											<i>where (required if property/value is not set)</i>
											The SQL statement to filter the child object by. 
											Child properties enclosed with &#39;{}&#39; will be resolved to their column names.
											</li>

										
<li>
											<b>key</b> (if <i>collection[@type]</i> = &#39;struct&#39;)<br/>
											The property to be used in the key when adding and retrieving
											items from parent. This property much have a unique value
											<br/>
											<i>property</i>The name of the property on the child TransferObject
											to be used as the key, 									
											e.g. &#39;permissionName&#39;.
										</li>

										
<li>
											<b>order</b> (optional if <i>collection[@type]</i> = &#39;array&#39;)<br/>
											The order in which to sort the collection.
											<br/>
											<i>property</i> The name of the property on the child TransferObject
											to sort the array by.
											<br/>

											<i>order</i> The order to sort by, either &#39;asc&#39; or &#39;desc&#39;.
										</li>
									
</ul>
								</li>
							
</ul>
						</li>
						
<li>
							<span id="function" />
							<b>function</b><br/>
							A cfml function that you want added to this TransferObject.<br/>
							TransferObjects can have multiple function declarations.
							<br/>
							Details on custom methods can be found at
							<a href="wiki/Custom_Methods.cfm" id="w">Custom Methods</a>.
							<br/>
							<i>name</i> The name of the function<br/>

							<i>access</i> Access of the function, public, private or package.<br/>
							<i>returntype</i> Type of what is returned by this function.<br/>
							
<ul>

								
<li>
									<b>argument</b><br/>

									A defined argument for the function<br/>
									A Function can have multiple function declarations.
									<br/>
									<i>name</i> The name of the argument<br/>
									<i>type</i> The type of the argument<br/>
									<i>required (optional)</i> If the argument is required, defaults to &#39;false&#39;.<br/>

									<i>default (optional)</i> The default value for this argument if it is not set. <br/>
								</li>
								
<li>
									<b>body</b><br/>
									The cfml body of the function.  It may be neccessary to utilise a CDATA declaration in this area.<br/>
									There can only be one body declaration per function.
								</li>

							
</ul>
								
						</li>
					
</ul>
				</li>
			
</ul>				
		</li>
	
</ul>
</li>

</ul>
