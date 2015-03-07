<h2>Using the Transfer Event Model</h2>

<p>Transfer has an event model that can be taken advantage of to notify other CFC&#39;s of updates, creates and deletes within the Transfer system, and essentially, the database.
</p>
<p>Since Coldfusion 7 does not have interfaces (and we don&#39;t really <i>need</i> to have them anyway), the methods required are set by convention. The object that is added as an observer must have the appropriate method defined as set below for it to work correctly.
</p>
<p>Each event action method, takes an argument of type <a class="externallink" href="/web/20120330055421/http://docs.transfer-orm.com/html/transferapi/transfer/com/events/TransferEvent.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/events/TransferEvent.html">transfer.com.events.TransferEvent</a> as an argument.  This gives them access to the TransferObject that the event has fired for.
</p>
<a id="AfterNew" name="AfterNew"></a><h3>AfterNew</h3>

<p>This event is fired after a TransferObject is created. This is after &#39;init()&#39; and &#39;configure()&#39; have been called on the TransferObject.
</p>
<p>Required method on the observer:
<code /></p>
<pre>
&#60;cffunction name=&#34;actionAfterNewTransferEvent&#34; hint=&#34;Actions an event before a create happens&#34; access=&#34;public&#34; returntype=&#34;void&#34; output=&#34;false&#34;&#62;
	&#60;cfargument name=&#34;event&#34; hint=&#34;The event object&#34; type=&#34;transfer.com.events.TransferEvent&#34; required=&#34;Yes&#34;&#62;
&#60;/cffunction&#62;
</pre>
 
<p>To add or remove a Observer for a AfterNewEvent:
</p>
<p><a class="externallink" href="/web/20120330055421/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#addAfterNewObserver()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#addAfterNewObserver()">Transfer.addAfterNewObserver(component)</a>
</p>
<p><a class="externallink" href="/web/20120330055421/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#removeAfterNewObserver()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#removeAfterNewObserver()">Transfer.removeAfterNewObserver(component)</a>
</p>
<a id="BeforeCreate" name="BeforeCreate"></a><h3>BeforeCreate</h3>

<p>This event is fired just before a TransferObject is inserted into the database.
</p>
<p>Required method on the observer:
<code /></p>
<pre>
&#60;cffunction name=&#34;actionBeforeCreateTransferEvent&#34; hint=&#34;Actions an event before a create happens&#34; access=&#34;public&#34; returntype=&#34;void&#34; output=&#34;false&#34;&#62;
 	&#60;cfargument name=&#34;event&#34; hint=&#34;The event object&#34; type=&#34;transfer.com.events.TransferEvent&#34; required=&#34;Yes&#34;&#62;
&#60;/cffunction&#62;
</pre> 

<p>To add or remove a Observer for a BeforeCreateEvent:
</p>
<p><a class="externallink" href="/web/20120330055421/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#addBeforeCreateObserver()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#addBeforeCreateObserver()">Transfer.addBeforeCreateObserver(component)</a>
</p>
<p><a class="externallink" href="/web/20120330055421/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#removeBeforeCreateObserver()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#removeBeforeCreateObserver()">Transfer.removeBeforeCreateObserver(component)</a>
</p>
<a id="AfterCreate" name="AfterCreate"></a><h3>AfterCreate</h3>

<p>This event is fired after a TransferObject is inserted into the database.
</p>
<p>Required method on the observer:
<code /></p>
<pre>
&#60;cffunction name=&#34;actionAfterCreateTransferEvent&#34; hint=&#34;Actions an event after a create happens&#34; access=&#34;public&#34; returntype=&#34;void&#34; output=&#34;false&#34;&#62;
 	&#60;cfargument name=&#34;event&#34; hint=&#34;The event object&#34; type=&#34;transfer.com.events.TransferEvent&#34; required=&#34;Yes&#34;&#62;
&#60;/cffunction&#62;
</pre>

<p>To add or remove an Observer for a AfterCreateEvent:
</p>
<p><a class="externallink" href="/web/20120330055421/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#addAfterCreateObserver()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#addAfterCreateObserver()">Transfer.addAfterCreateObserver(component)</a>
</p>
<p><a class="externallink" href="/web/20120330055421/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#removeAfterCreateObserver()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#removeAfterCreateObserver()">Transfer.removeAfterCreateObserver(component)</a>
</p>
<a id="BeforeUpdate" name="BeforeUpdate"></a><h3>BeforeUpdate</h3>

<p>This event is fired just before a TransferObject is updated in the database.
</p>
<p>Required method on the observer:
<code /></p>
<pre>
&#60;cffunction name=&#34;actionBeforeUpdateTransferEvent&#34; hint=&#34;Actions an event before a update happens&#34; access=&#34;public&#34; returntype=&#34;void&#34; output=&#34;false&#34;&#62;
 	&#60;cfargument name=&#34;event&#34; hint=&#34;The event object&#34; type=&#34;transfer.com.events.TransferEvent&#34; required=&#34;Yes&#34;&#62;
&#60;/cffunction&#62;
</pre>

<p>Do note, that if there is no change to the updated TransferObject, it will not be updated, and therefore the BeforeUpdate Event will not be fired.
</p>
<p>To add or remove a Observer for a BeforeUpdateEvent:
</p>
<p><a class="externallink" href="/web/20120330055421/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#addBeforeUpdateObserver()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#addBeforeUpdateObserver()">Transfer.addBeforeUpdateObserver(component)</a>
</p>
<p><a class="externallink" href="/web/20120330055421/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#removeBeforeUpdateObserver()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#removeBeforeUpdateObserver()">Transfer.removeBeforeUpdateObserver(component)</a>
</p>
<a id="AfterUpdate" name="AfterUpdate"></a><h3>AfterUpdate</h3>

<p>This event is fired after a TransferObject is updated in the database.
</p>
<p>Required method on the observer:
<code /></p>
<pre>
&#60;cffunction name=&#34;actionAfterUpdateTransferEvent&#34; hint=&#34;Actions an event after a update happens&#34; access=&#34;public&#34; returntype=&#34;void&#34; output=&#34;false&#34;&#62;
 	&#60;cfargument name=&#34;event&#34; hint=&#34;The event object&#34; type=&#34;transfer.com.events.TransferEvent&#34; required=&#34;Yes&#34;&#62;
&#60;/cffunction&#62;
</pre>

<p>Do note, that if there is no change to the updated TransferObject, it will not be updated, and therefore the AfterUpdate Event will not be fired.
</p>
<p>To add or remove a Observer for a AfterUpdateEvent:
</p>
<p><a class="externallink" href="/web/20120330055421/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#addAfterUpdateObserver()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#addAfterUpdateObserver()">Transfer.addAfterUpdateObserver(component)</a>
</p>
<p><a class="externallink" href="/web/20120330055421/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#removeAfterUpdateObserver()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#removeAfterUpdateObserver()">Transfer.removeAfterUpdateObserver(component)</a>
</p>
<a id="BeforeDelete" name="BeforeDelete"></a><h3>BeforeDelete</h3>

<p>This event is fired just before a TransferObject is deleted in the database.
</p>
<p>Required method on the observer:
<code /></p>
<pre>
&#60;cffunction name=&#34;actionBeforeDeleteTransferEvent&#34; hint=&#34;Actions an event before a delete happens&#34; access=&#34;public&#34; returntype=&#34;void&#34; output=&#34;false&#34;&#62;
 	&#60;cfargument name=&#34;event&#34; hint=&#34;The event object&#34; type=&#34;transfer.com.events.TransferEvent&#34; required=&#34;Yes&#34;&#62;
&#60;/cffunction&#62;
</pre>

<p>To add or remove a Observer for a BeforeDeleteEvent:
</p>
<p><a class="externallink" href="/web/20120330055421/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#addBeforeDeleteObserver()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#addBeforeDeleteObserver()">Transfer.addBeforeDeleteObserver(component)</a>
</p>
<p><a class="externallink" href="/web/20120330055421/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#removeBeforeDeleteObserver()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#removeBeforeDeleteObserver()">Transfer.removeBeforeDeleteObserver(component)</a>
</p>
<a id="AfterDelete" name="AfterDelete"></a><h3>AfterDelete</h3>

<p>This event is fired after a TransferObject is deleted in the database.
</p>
<p>Required method on the observer:
</p>
<p><code /></p>
<pre>
&#60;cffunction name=&#34;actionAfterDeleteTransferEvent&#34; hint=&#34;Actions an event after a delete happens&#34; access=&#34;public&#34; returntype=&#34;void&#34; output=&#34;false&#34;&#62;
 	&#60;cfargument name=&#34;event&#34; hint=&#34;The event object&#34; type=&#34;transfer.com.events.TransferEvent&#34; required=&#34;Yes&#34;&#62;
&#60;/cffunction&#62;
</pre>

<p>To add or remove a Observer for a AfterDeleteEvent:
</p>
<p><a class="externallink" href="/web/20120330055421/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#addAfterDeleteObserver()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#addAfterDeleteObserver()">Transfer.addAfterDeleteObserver(component)</a>
</p>
<p><a class="externallink" href="/web/20120330055421/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#removeAfterDeleteObserver()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html#removeAfterDeleteObserver()">Transfer.removeAfterDeleteObserver(component)</a>
</p>
<a id="See_Also" name="See_Also"></a><h3>See Also</h3>


<ul>
<li><a class="externallink" href="/web/20120330055421/http://www.fancybread.com/blog/index.cfm/2008/1/3/Working-with-Transfer-ORM-An-Event-Model-Example" rel="nofollow" title="http://www.fancybread.com/blog/index.cfm/2008/1/3/Working-with-Transfer-ORM-An-Event-Model-Example">Working with Transfer ORM: An Event Model Example</a> (Paul Marcotte) <br/> Paul gives a good overview on how to use the Transfer Event model to provide basic dependency injection
</li>
<li><a class="externallink" href="/web/20120330055421/http://www.silverwareconsulting.com/index.cfm/2008/5/21/My-Take-on-Transfer-ORM-Event-Model-Examples--BeforeCreate-Example" rel="nofollow" title="http://www.silverwareconsulting.com/index.cfm/2008/5/21/My-Take-on-Transfer-ORM-Event-Model-Examples--BeforeCreate-Example">My Take on Transfer ORM Event Model - BeforeCreate Example</a> (Bob Silverberg)<br/>Utilising the Transfer Event Model to set Created and Updated dates on Transfer Objects automatically.
</li></ul>

<p /></p>
