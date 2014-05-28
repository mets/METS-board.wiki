<a href="http://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html#sec14.16">http://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html#sec14.16</a> Content Range<br />
<br />
<a href="http://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html#sec14.35">http://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html#sec14.35</a> Range<br />
<br />
It is common practice to &#39;cat&#39; multiple files into one larger files for a variety of reasons. Some file formats do this (WARC?). Other times this is done because of particularities of the underlying storage mechanism are optimized for physical files of a certain size. In these cases, the file we are describing may actually be split across two physical files.<br />
<br />
In these cases, byte ranges need to be recorded in addition to the xlink:href. If these files are sitting in a modern apache server, HTTP headers can be specified to retrieve the &#34;real&#34; file out of the concatenated file.<br />
<br />
METS needs some mechanism in FLocat to record information sufficient for a developer to be able to generate the headers needed to get the file that is being described by the METS document.<br />
<br />
<hr />
<br />
Also, what about headers that would influence content negotiation of the xlink:href; should these be supported somehow as well? Maybe we need a generic header mechanism?<br />
<br />
