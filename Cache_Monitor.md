<h2>Cache Monitor</h2>

<p>When developing with Transfer, it is generally advisable to have some cache expiry configured, in order to get the optimal balance between memory usage, and performance gain from caching TransferObjects.
</p>
<p>The Cache Monitor is a easy way to view what is going on inside the Transfer cache at any given moment.
</p>
<a id="Cache_Monitor" name="Cache_Monitor"></a><h3>Cache Monitor</h3>

<p>The <a class="externallink" href="/web/20120330151921/http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html">CacheMonitor.cfc</a> is available from <a class="externallink" href="/web/20120330151921/http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/Transfer.html">transfer.com.Transfer</a>, via the <i>getCacheMonitor()</i> method.
</p>
<p>For example:
</p>
<p /><pre class="code">
<strong><font color="#7F0055">&#60;cfset</font></strong> monitor = application.transferFactory.getTransfer().getCacheMonitor() <font color="#7F0055">/&#62;</font>
</pre>

<a id="Cache_Monitor_Reports" name="Cache_Monitor_Reports"></a><h3>Cache Monitor Reports</h3>

<p>Transfer comes bundled with two reports, a basic report, and a detailed report, which can be quickly and easily used to display the state of the Transfer cache.
</p>
<p>For more details, see the <a href="wiki/Cache_Report_Custom_Tag.cfm" id="w">Cache Report Custom Tag</a>
</p>
<a id="Cache_Monitor_Methods" name="Cache_Monitor_Methods"></a><h3>Cache Monitor Methods</h3>

<a id="General" name="General"></a><h4>General</h4>

<a id="getCachedClasses()" name="getCachedClasses()"></a><h5>getCachedClasses()</h5>
<p>(<a class="externallink" href="/web/20120330151921/http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getCachedClasses()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getCachedClasses()">API</a>)
</p>
<p>This returns all the cached classes that currently reside in Transfer.
</p>
<a id="getCacheSettings(className)" name="getCacheSettings(className)"></a><h5>getCacheSettings(className)</h5>
<p>(<a class="externallink" href="/web/20120330151921/http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getCacheSettings()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getCacheSettings()">API</a>)
</p>
<p>Gets the settings for the particular class, with a struct with the following keys:
</p>
<ul>
<li>scope
</li>
<li>maxobjects
</li>
<li>maxminutespersisted
</li>
<li>accessedminutestimeout
</li></ul>

<a id="Size" name="Size"></a><h4>Size</h4>

<p>These methods count how many objects are stored in a specific set inside the cache.
</p>
<a id="getEstimatedSize(className)" name="getEstimatedSize(className)"></a><h5>getEstimatedSize(className)</h5>
<p>(<a class="externallink" href="/web/20120330151921/http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getEstimatedSize()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getEstimatedSize()">API</a>)
</p>
<p>A fast lookup of how many items in the cache, simply by checking its size, which may not be exactly accurate. 
</p>
<a id="getCalculatedSize(className)" name="getCalculatedSize(className)"></a><h5>getCalculatedSize(className)</h5>
<p>(<a class="externallink" href="/web/20120330151921/http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getCalculatedSize()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getCalculatedSize()">API</a>)
</p>
<p>A slow look at how many items are in cache, where a copy of the cache is taken, and inspected item by item.
</p>
<a id="getTotalEstimatedSize()" name="getTotalEstimatedSize()"></a><h5>getTotalEstimatedSize()</h5>
<p>(<a class="externallink" href="/web/20120330151921/http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getTotalEstimatedSize()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getTotalEstimatedSize()">API</a>)
</p>
<p>The estimated size total for all classes in the cache.
</p>
<a id="getTotalCalculatedSize()" name="getTotalCalculatedSize()"></a><h5>getTotalCalculatedSize()</h5>
<p>(<a class="externallink" href="/web/20120330151921/http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getTotalCalculatedSize()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getTotalCalculatedSize()">API</a>)
</p>
<p>The calculated size total for all classes in the cache.
</p>
<a id="Hits" name="Hits"></a><h4>Hits</h4>

<p>Hits occur when an object is requested from the cache, and the cache already has available to return.
</p>
<a id="getHits(className)" name="getHits(className)"></a><h5>getHits(className)</h5>
<p>(<a class="externallink" href="/web/20120330151921/http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getHits()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getHits()">API</a>)
</p>
<p>Returns the number of hits for that class 
</p>
<a id="getTotalHits()" name="getTotalHits()"></a><h5>getTotalHits()</h5>
<p>(<a class="externallink" href="/web/20120330151921/http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getTotalHits()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getTotalHits()">API</a>)
</p>
<p>Returns the total number of hits, for all cached classes.
</p>
<a id="Misses" name="Misses"></a><h4>Misses</h4>

<p>Misses occur when an object is requested from the cache, but it does not exist.
</p>
<a id="getMisses(className)" name="getMisses(className)"></a><h5>getMisses(className)</h5>
<p>(<a class="externallink" href="/web/20120330151921/http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getMisses()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getMisses()">API</a>)
</p>
<p>Returns the number of misses for that class 
</p>
<a id="getTotalMisses()" name="getTotalMisses()"></a><h5>getTotalMisses()</h5>
<p>(<a class="externallink" href="/web/20120330151921/http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getTotalMisses()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getTotalMisses()">API</a>)
</p>
<p>Returns the total number of misses, for all cached classes.
</p>
<a id="Hit/Miss_Ratios" name="Hit/Miss_Ratios"></a><h4>Hit/Miss Ratios</h4>

<p>A ratio greater than 1 between hits and misses is ideal, as it means that more often than not, an object is being retrieved from the cache, rather than having to go to the database.
</p>
<a id="getHitMissRatio(className)" name="getHitMissRatio(className)"></a><h5>getHitMissRatio(className)</h5>
<p>(<a class="externallink" href="/web/20120330151921/http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getHitMissRatio()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getHitMissRatio()">API</a>)
</p>
<p>Returns the ratio of hits vs misses. Values above 1 mean that more hits are occurring more than misses. 
</p>
<a id="getTotalHitMissRatio()" name="getTotalHitMissRatio()"></a><h5>getTotalHitMissRatio()</h5>
<p>(<a class="externallink" href="/web/20120330151921/http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getTotalHitMissRatio()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getTotalHitMissRatio()">API</a>)
</p>
<p>Returns the ratio of total hits vs total misses. Values above 1 mean that more hits are occurring than misses.
</p>
<a id="Evictions" name="Evictions"></a><h4>Evictions</h4>

<p>Evictions are when an object is dropped from the cache, either by the JVM, or by expiry configuration settings.
</p>
<a id="getEvictions(className)" name="getEvictions(className)"></a><h5>getEvictions(className)</h5>
<p>(<a class="externallink" href="/web/20120330151921/http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getEvictions()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getEvictions()">API</a>)
</p>
<p>Returns the total number of cache evictions for this class 
</p>
<a id="getTotalEvictions(className)" name="getTotalEvictions(className)"></a><h5>getTotalEvictions(className)</h5>
<p>(<a class="externallink" href="/web/20120330151921/http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getTotalEvictions()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#getTotalEvictions()">API</a>)
</p>
<p>Returns the the total number of cache evictions.
</p>
<a id="Resets" name="Resets"></a><h4>Resets</h4>

<p>In some instances, it may be useful to reset some of the cache tracking data back to 0.  This is probably most useful when running taking snapshots of the cache at scheduled time intervals.
</p>
<a id="resetHitsAndMisses()" name="resetHitsAndMisses()"></a><h5>resetHitsAndMisses()</h5>
<p>(<a class="externallink" href="/web/20120330151921/http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#resetHitsAndMisses()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#resetHitsAndMisses()">API</a>)
</p>
<p>Resets the Hit and Miss counters back to 0 
</p>
<a id="resetEvictions()" name="resetEvictions()"></a><h5>resetEvictions()</h5>
<p>(<a class="externallink" href="/web/20120330151921/http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#resetEvictions()" rel="nofollow" title="http://docs.transfer-orm.com/html/transferapi/transfer/com/cache/CacheMonitor.html#resetEvictions()">API</a>)
</p>
<p>Resets eviction counters back to 0
</p>
<p /></p>

