<h2>Handling Null Values</h2>

<a id="Retrieving_NULL_Value" name="Retrieving_NULL_Value"></a><h3>Retrieving NULL Value</h3>

<p>Since ColdFusion does not have native support for &#39;null&#39; values, if a NULL value is stored in the database, configurable values are assigned when a NULL value in the database is retrieved.
</p>
<p>The default values set to a TransferObject property when as NULL value in the database are found are:
</p>

<div style="page-break-inside:	avoid;">
<table border="1" cellpadding="2">
<tr>
<th>Type
</th>
<th>Value
</th>
<th>Comment
</th></tr>
<tr>
<td>numeric
</td>
<td>0
</td>
<td>Interpreted as a empty value, hence 0
</td></tr>
<tr>
<td>string
</td>
<td>&#39;&#39;
</td>
<td>Interpreted as an empty value, hence the empty string
</td></tr>
<tr>
<td>date
</td>
<td>1-January-0100
</td>
<td>This is the earliest date ColdFusion can create.
</td></tr>
<tr>
<td>boolean
</td>
<td>false
</td>
<td>NULL is not True, hence it is false.
</td></tr>
<tr>
<td>UUID
</td>
<td>00000000-0000-0000-0000000000000000
</td>
<td>UUID with only 0&#39;s
</td></tr>
<tr>
<td>GUID
</td>
<td>00000000-0000-0000-0000-000000000000
</td>
<td>GUID with only 0&#39;s
</td></tr>
<tr>
<td>binary
</td>
<td>[]
</td>
<td>An empty byte array
</td></tr></table></div>

<p>These values can be overwritten by the &#39;nullValues&#39; element in the <a href="wiki/Transfer_Configuration_File.cfm" id="w">Transfer Configuration File</a>, as well as with the &#39;@nullValue&#39; attribute on an individual &#39;property&#39; element, but only if the &#39;nullable&#39; attribute on the property is set to &#39;true&#39;.
</p>
<p>If the property value equals the configured NULL value, the &#39;get<i>property[@name]</i>IsNull()&#39; will return &#39;true&#39;.
</p>
<a id="Inserting_Null_Values" name="Inserting_Null_Values"></a><h3>Inserting Null Values</h3>

<p>If Transfer finds the value of the &#39;property&#39; is the same as the configured Null value for that property, and &#39;nullable&#39; is set to &#39;true&#39; it will insert a NULL value into the database instead of the actual value of the property.
</p>
<p>The shorthand way to set the TransferObject&#39;s property to the configured NULL value is by calling the &#39;set<i>property[@name]</i>Null()&#39; method on the TransferObject.
</p>
<a id="Foreign_Keys" name="Foreign_Keys"></a><h3>Foreign Keys</h3>

<p>Transfer will also INSERT or UPDATE NULL values in the Foreign Key of a manytoone Child if it has not been set or in the Foreign key of a onetomany parent that has not been set.
</p>
<p /></p>
