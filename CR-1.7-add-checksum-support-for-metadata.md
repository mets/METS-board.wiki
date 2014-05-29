When packaging METS files together with content and metadata files for archiving or exchange, several institutions have found it necessary to inventory metadata files in the fileSec in order to have a place to record checksum information. This means the files are referenced or wrapped in the fileSec and then ref&#39;d again in the appropriate metadata element, and muddies the content file/metadata file distinction (which may not matter). Should the Board consider adding optional CHECKSUM and CHECKSUMTYPE attributes to mdRef and mdWrap?<br />
<br />
<hr />
<br />
Robin Wendler, Harvard<br />
<br />
<hr />
<br />
From: Metadata Encoding and Transmission Standard <a href="mailto%3AMETS%40loc.gov">mailto:METS@loc.gov</a><br />
On Behalf Of Robin Wendler<br />
Sent: Monday, April 16, 2007 6:22 PM<br />
To: <a href="mailto:METS%40LISTSERV.LOC.GOV">METS@LISTSERV.LOC.GOV</a><br />
Subject: Re: <a href="METS">METS</a> Fwd: Where do checksums for metadata belong?<br />
<br />
Hi, Patrick -- mdRef was the original case, but I think relevant mdWrap<br />
cases would be if you have a base-64 encoded MARC record as wrapped<br />
descriptive metadata or some proprietary audio auxiliary files as<br />
base-64<br />
encoded tech metadata -- that is, metadata that will never be used in<br />
the<br />
context of the METS file itself but will need to be unpacked for use in<br />
another application. As an archive, you still need to know that that<br />
chunk<br />
came to you accurately and intact. Perhaps as part of ingestion process<br />
for a given object profile, you would take METS apart and check each<br />
piece. Even if the entire METS with the wrapped metadata matches its<br />
supplied checksum, a failure to match a checksum on a wrapped component<br />
could help identify and isolate a processing failure by the supplier.<br />
<br />
Can you tell I am making this up? I am prepared to be told this is a<br />
bogus<br />
case. What do you think?<br />
<br />
<hr />
<br />
Robin<br />
<br />
On Mon, 16 Apr 2007, Yott, Patrick wrote:<br />
<br />
<blockquote>
	Robin,<br />
	<br />
	I think the checksum option for mdRef elements is an interesting idea.</blockquote>
<br />
I&#39;m trying to get my head around how it would be used with the mdWrap<br />
element since the data is internal to the document itself. Do you have<br />
an example you can forward?<br />
<br />
<blockquote>
	<br />
	Thanks,<br />
	<br />
	Patrick<br />
	&#160;</blockquote>
