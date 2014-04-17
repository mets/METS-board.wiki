Got a sample from Justin Littman at LC.<br />
No one responded to the email to join a group on this issue.<br />
<br />
[ note from call with Nancy; see p. 212 premis final report ]<br />
<br />
<hr />
<br />
From: Justin Littman &#60;<a href="mailto:jlit%40loc.gov">jlit@loc.gov</a>&#62;<br />
To: <a href="mailto:brian.tingle%40ucop.edu">brian.tingle@ucop.edu</a><br />
Subject: Re: METS and digital signatures<br />
Date: Thu, 20 Jul 2006 07:08:21 -0400<br />
<br />
<img alt="file: 1905013101_1.xml" class="st-widget st-inline-widget" data-wafl="{file: 1905013101_1.xml}" src="/data/wafl/file%3A%201905013101_1.xml" /><br />
Brian-<br />
<br />
Attached please find a sample METS record that makes use of an AMDID attribute on the metsHdr element. In the case of NDNP, the AMDID is used to reference two dmdSecs. The first is a digital signature for the METS record. (We chose to use XML digital signatures in their standard representation, rather than transform to PREMIS.) The second is a PREMIS record for the METS record. (The PREMIS record is used to indicate some significant properties of the METS records, viz., ways in which the record has been allowed to deviate from the profile.)<br />
<br />
Let me know how I can be of further assistance.<br />
<br />
Best.<br />
Justin<br />
<br />
<hr />
<br />
From: <a href="mailto:brian.tingle@ucop.edu">Brian Tingle</a><br />
Date: Mon, 17 Jul 2006 11:25:16 -0700<br />
<br />
The person at LC interested in METS and digital signatures is Justin<br />
Littman. Justin is working on the National Digital Newspaper Project. Nate<br />
Trail told that someone on the Board was asking...<br />
<br />
Morgan<br />
<br />
<hr />
<br />
Sent email to <a href="mailto:jlit%40loc.gov">jlit@loc.gov</a> to ask for input into this issue / examples of signed METS.<br />
<br />
<i>contributed by <img alt="user: brian.tingle@ucop.edu" class="st-widget st-inline-widget" data-wafl="{user: brian.tingle@ucop.edu}" src="/data/wafl/user%3A%20brian.tingle%40ucop.edu" /> on <img alt="date: 2006-07-19 23:47:55 GMT" class="st-widget st-inline-widget" data-wafl="{date: 2006-07-19 23:47:55 GMT}" src="/data/wafl/date%3A%202006-07-19%2023%3A47%3A55%20GMT" /></i><br />
<br />
<blockquote>
	<blockquote>
		<blockquote>
			Brian Tingle &#60;<a href="mailto:brian.tingle%40ucop.edu">brian.tingle@ucop.edu</a>&#62; 07/19/06 7:46 PM &#62;&#62;&#62;</blockquote>
	</blockquote>
</blockquote>
<br />
Hi Justin,<br />
<br />
I&#39;m on the METS Editorial Board and I&#39;ve been assigned to investigate<br />
digital signatures and METS based on a recommendation for a change to<br />
the METS schema which was attributed to you.<br />
<br />
Your request, as I understand it, is to put an AMDID attribute on the<br />
mets:metsHdr element. The Board is trying to be more systematic<br />
regrading changes to the schema, and it was decided at the last Board<br />
meeting that -- rather than just adding in this attribute without really<br />
seeing an example of how it would be used -- that we should form a<br />
signatures group to come up with a more comprehensive recommendation for<br />
the use of XML Signature in METS.<br />
<br />
No one on the METS list seemed interested in being on such a group; so<br />
I&#39;ve been reading a bunch of old PREMIS emails and documents about<br />
signatures. At the very least, I&#39;ve learned from them that we are<br />
talking really about digital signatures that happen to be applied to XML<br />
Documents, not necessarily &#39;XML Signatures&#39; from the w3c.<br />
<br />
What I would like to know at this point is if you could send me some of<br />
the METS that rumor has it you have created that need/use this attribute<br />
in order to indicate that the signature is metadata about the METS<br />
document itself. (From the National Digital Newspaper NDIIP project)<br />
<br />
Then I would like to work with you to prepare a short proposal for the<br />
change request that we can send to the METS list in advance of this<br />
Fall&#39;s Board meeting.<br />
<br />
Thanks for any input you might have into this issue.<br />
<br />
<ul>
	<li>
		<ul>
			<li>
				Brian Tingle</li>
		</ul>
	</li>
</ul>
Co-Chair, METS Editorial Board<br />
<br />
