If I recall correctly, there was some reason not do to this on the elements where we already have xlink:.<br />
<br />
But the basic idea is that on as many elements as practical, or maybe a restricted set of elements, allow any attribute as long as it is in an xmlns.<br />
<br />
&#60;div xmlns:ext=&#34;httpx://example.com/my-extension&#34; ext:fred=&#34;gravy&#34; TYPE=&#34;image&#34;&#62;<br />
<br />
if there is an xsiSchemaLocation for httpx://example.com/my-extension it should get validated against it.<br />
<br />
(httpx is to prevent auto linking in the example)<br />
<br />
<hr />
<br />
Note added by Rick Beaubien<br />
<br />
It appears to me that we would need to add the following element to the elements that declare the attributes for each element on which we wish to support anyAttribute:<br />
<br />
&#60;xsd:anyAttribute namespace=&#34;##other&#34; processContents=&#34;lax&#34;/&#62;<br />
<br />
Offhand, I can&#39;t see why anyAttribute shouldn&#39;t be supported on elements which also include xlink defined attributes.<br />
<br />
