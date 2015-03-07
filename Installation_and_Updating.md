<h2>Installation</h2>

<p>To install Transfer, the following steps must be followed.
</p>
<p />
<ol>


<li><a class="externallink" href="/web/20120330152152/http://www.transfer-orm.com/?action=transfer.download" rel="nofollow" title="http://www.transfer-orm.com/?action=transfer.download">Download Transfer.</a> </li>

<li>Either place the directory &#39;/transfer/&#39; in the webroot of your server, or create a mapping called &#39;/transfer&#39; to the &#39;/transfer/&#39; folder. </li>

<li>Write an xml config file that outlines the database connectivity details.<br/><a href="wiki/Datasource_Configuration_File.cfm" id="w">Datasource Configuration File</a>
<p /></li>

<li>Write an xml config file that outlines the objects and classes for transfer to manufacture.<br/><a href="wiki/Transfer_Configuration_File.cfm" id="w">Transfer Configuration File</a></li>

<li>Create a singleton of <a class="externallink" href="/web/20120330152152/http://docs.transfer-orm.com/html/transferapi/transfer/TransferFactory.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/TransferFactory.html">transfer.TransferFactory</a>. 

<p><div class="cbox_messagebox_warning"><p class="cbox_messagebox">
The paths that are passed in as arguments to <a class="externallink" href="/web/20120330152152/http://docs.transfer-orm.com/html/transferapi/transfer/TransferFactory.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/TransferFactory.html">transfer.TransferFactory</a> are all relative, and should be passed from root, i.e. starting with &#39;/&#39;.<br/>This is particularly important for the definitions directory, as it is used to cfinclude files from, so it must either be from the web root, or point to a ColdFusion Mapping
</p></div>
</p>
<p>For example: 
</p>
<p /><pre class="code">
application.transferFactory = <b><font color="#7F0055">createObject</font></b>(<font color="#2A00FF">&#34;component&#34;</font>, <font color="#2A00FF">&#34;transfer.TransferFactory&#34;</font>).init(
 							<font color="#2A00FF">&#34;/myapp/configs/datasource.xml&#34;</font>, 
 							<font color="#2A00FF">&#34;/myapp/configs/xml/transfer.xml&#34;</font>,
 							<font color="#2A00FF">&#34;/myapp/definitions&#34;</font>);
</pre>



<p>The TransferFactory can also be instantiated by passing a <a class="externallink" href="/web/20120330152152/http://docs.transfer-orm.com/html/transferapi/transfer/com/config/Configuration.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/config/Configuration.html">transfer.com.config.Configuration</a> object to the TransferFactory, for example:  
</p>
<p /><pre class="code">
config = <b><font color="#7F0055">createObject</font></b>(<font color="#2A00FF">&#34;transfer.com.config.Configuration&#34;</font>).init(
 							<font color="#2A00FF">&#34;/myapp/configs/datasource.xml&#34;</font>, 
 							<font color="#2A00FF">&#34;/myapp/configs/xml/transfer.xml&#34;</font>,
 							<font color="#2A00FF">&#34;/myapp/definitions&#34;</font>);
 
application.transferFactory = <b><font color="#7F0055">createObject</font></b>(<font color="#2A00FF">&#34;component&#34;</font>, <font color="#2A00FF">&#34;transfer.TransferFactory&#34;</font>).init(configuration=config);
</pre>

<p /></li>


<li>All interaction with Transfer is now done through the instantiated <a class="externallink" href="/web/20120330152152/http://docs.transfer-orm.com/html/transferapi/transfer/TransferFactory.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/TransferFactory.html">transfer.TransferFactory</a>.</li>

</ol>

<p><div class="cbox_messagebox_info"><p class="cbox_messagebox">
If you change any of your configuration, you will need to re-create your TransferFactory as it retains a memory resident copy of it..
</p></div>
</p>
<a id="Updating_from_a_previous_version" name="Updating_from_a_previous_version"></a><h2>Updating from a previous version</h2>

<p>If you are updating from a previous version of Transfer,
</p>

<ol>
<li>You will need to delete all of your .transfer generated files. In each version of Transfer it is likely that the details written in these files will differ greatly from the previous version.
</li>
<li>If the previous version of Transfer contains a Java Library (.jar) file, it is likely that you will not be able to delete it. Simply place the newer Transfer .jar files in the same library, and the previous version will be ignored by Transfer. Once the ColdFusion server is reset, or the garbage collector picks up the Object that references the file, you will be able to delete it.
</li></ol>

<p /></p>
