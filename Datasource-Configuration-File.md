<p>This configuration file sets the details on the datasource that Transfer is going to be connected to, and results in the <a class="externallink" href="/web/20120330151930/http://docs.transfer-orm.com/html/transferapi/transfer/com/sql/Datasource.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/sql/Datasource.html">transfer.com.sql.Datasource</a> bean that is available from <a class="externallink" href="/web/20120330151930/http://docs.transfer-orm.com/html/transferapi/transfer/TransferFactory.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/TransferFactory.html"><a class="externallink" href="/web/20120330151930/http://docs.transfer-orm.com/html/transferapi/transfer/TransferFactory.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/TransferFactory.html">http://docs.transfer-orm.com/html/transferapi/transfer/TransferFactory.html</a></a>.
</p>
<p>The xml schema file can be found at: <a class="externallink" href="/web/20120330151930/http://www.transfer-orm.com/transfer/resources/xsd/datasource.xsd" rel="nofollow" title="http://www.transfer-orm.com/transfer/resources/xsd/datasource.xsd">/transfer/resources/xsd/datasource.xsd</a>.
</p>
<p>It is <b>highly recommended</b> that when creating a new datasource xml file, you validate your xml against this xml schema.
</p>
<a id="Elements" name="Elements"></a><h2>Elements</h2>


<ul>
<li><b>datasource</b><br/> Top level element for the xml file.
<ul>
<li><b>name</b><br/> The name of the datasource as defined in the ColdFusion Administrator
</li>
<li><b>username</b><br/> If a username is required with every query, specify it here. If not, leave blank.
</li>
<li><b>password</b><br/> If a password is required with every query, specify it here. If not, leave blank.
</li></ul></li></ul>
