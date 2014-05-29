Report on METS Implementation Meeting of 15 June 2006<br />
<br />
<h4>
	Workshop Goals:</h4>
Sponsored by the METS Editorial Board, the first METS Implementation Meeting was held on June 15, 2006 in as a post-meeting workshop in conjunction with the Joint Conference on Digital Libraries. Goals for the MIM were twofold:<br />
<br />
<ul>
	<li>
		Provide an opportunity for representatives of METS implementations to meet and engage in technical discussions on issues related to the implementation and use of METS;</li>
	<li>
		Provide feedback to the METS Editorial Board regarding barriers to implementation and common problems that impede implementation so that the Board can prioritize strategic choices that would best facilitate the effective use of METS, and support the development of the METS community.</li>
</ul>
<h4>
	Participants and Workshop Format:</h4>
Workshop participants representing at least twenty institutions from around the world provided extended introductions to their institutions. These introductions plus the &#8220;Lightning Talks&#8221; contributed by a number of participants focused the topics to be discussed.<br />
<br />
<h4>
	<a href="Implementation%20Status">Implementation Status</a>:</h4>
Participants recognized that the adoption of profiles was key to distributed use of METS. Consequently, the discussion identified barriers to the development and formal documentation of profiles, and generated ideas for facilitating profile development. Participants noted a reluctance to officially register a profile until it was well developed and tested internally. Formal registration implies a more formal and arduous approach to instituting changes in the profile, especially when used by others. Moving from a local environment to more distributed use is made more difficult by the need to replace local identifiers with the identifiers assigned once the profile is registered.<br />
<br />
To facilitate the development and registration of profiles, participants suggested the creation and maintenance of a public &#8220;<a href="MIM%20Wiki">METS Profile Playground</a>&#8221; to which METS community members could contribute drafts of profiles, or sections of profiles under development. Sections of the Profile Playground could correlate to the various sections of the METS Profile Schema. Participants expressed interest in exploring the modularization of profiles to allow better development of profile subsections. Another key consideration was the enhancement of the METS website to allow better searching and browsing of the schemas, the documentation and the example METS instances.<br />
<br />
<h4>
	<a href="Tool%20Status">Tools</a>:</h4>
Of primary interest for the Tools discussion was identification of new and developing METS related tools as well as the needs for other tools. What ways could communication among tool developers be improved, and how could commercial tool developers become involved?<br />
<br />
Lightening Talks revealed the existence of the following METS related tools besides the ones already noted on the <a href="http://www.loc.gov/standards/mets/mets-tools.html">METS website (Tools &#38; Utilities)</a>:<br />
<br />
<ul>
	<li>
		<a href="http://seventrain.sourceforge.net/">7train</a>, an XSLT METS generation framework tool created by the California Digital Library;</li>
	<li>
		<a href="http://metsnavigator.sourceforge.net/">METS Navigator</a>, designed to deliver multi-page objects developed by Indiana University (<a href="http://www.dlib.indiana.edu/%7Ejenlrile/presentations/mim2006/">presentation notes</a>);</li>
	<li>
		<a href="http://bnd.bn.pt/tec/contente/index.html">ContentE</a> (in Portuguese with <a href="http://translate.google.com/translate?hl=en&amp;sl=pt&amp;u=http://bnd.bn.pt/tec/contente/index.html&amp;sa=X&amp;oi=translate&amp;resnum=1&amp;ct=result&amp;prev=/search%3Fq%3DcontentE%2Bsite:*.pt%26hl%3Den%26hs%3DUDy%26lr%3D%26safe%3Doff%26client%3Dfirefox-a%26rls%3Dorg.mozilla:en">English translation</a>-&#62;), designed to support the construction of formal structures of digital objects developed by the National Library or Portugal;</li>
	<li>
		<a href="http://www.rescarta.org/R_Tools.htm">ResCarta</a> tools, an open source suite of tools for building small digital collections using METS, MIX and MODS;</li>
	<li>
		A collection of stylesheets created by the Library of Congress to take existing HTML data from an integrated library system catalog and a file system, and transform it into a displayable, navigable XML structure (METS/MODS) <a href="http://www.diglib.org/forums/spring2006/presentations/trail0406_files/frame.htm">presentation</a>.</li>
</ul>
Discussion following the presentations generated the identification of other classes of tools needed such as tools encapsulating preservation related information. A suggestion was made to have a METS Tools event to which commercial and non-profile developers could be invited.<br />
<br />
<h4>
	<a href="METS%20API">METS API</a>:</h4>
The operative question for this part of the discussion followed naturally from the Tools discussion, i.e., is there a need for a METS API and reference implementation? If so, what is needed in a METS API that XML API&#8217;s cannot provide? Given that Apache xmlbean and Harvard University&#8217;s <a href="http://hul.harvard.edu/mets/">METS toolkit</a> are available for Java, is there a need for similar functionality in other languages?<br />
<br />
The Lightening Talk provided background information on the questions, and on a draft METS Beans application that has been created by Markus Enders (SUB G&#246;ttingen) (<a href="http://tinyurl.com/ezmdm">presentation and METS Beans attachments</a>). From subsequent discussion, it was clear that a METS API could be useful at some level for the overall objectives of saving time in creating and parsing METS, and avoiding the generation of invalid data. Two levels for an API were defined: Level one was a means to allow access to single METS elements, attributes and their relationships. Level two would allow more complex functions, such as creating instances of external schemas (MODS, PREMIS, etc.) Participants thought that the second level, and a third level (METS Profile aware) would be the most useful. They identified barriers related to creation of specifications for the API, actual code development, maintenance of the API, and licensing, but seemed to think that the idea had great merit and worth pursuing.<br />
<br />
<h4>
	<a href="Related%20Standards">External Schema</a>:</h4>
Participating institutions were using many of the endorsed external schema including MODS, MARCXML, Dublin Core, LOM, and DDI for descriptive metadata as well as MIX, textMD, AES, and the LC/AV elements for technical metadata. While many of the institutions were using METSRights for documenting access levels and rights owners, there was a general interest in making more examples visible with the various schema options available for rights, and for use of PREMIS for preservation metadata, as well as technical for a PDF application.<br />
<br />
<h4>
	<a href="Community%20Development">Community Development</a>:</h4>
Suggestions for building a stronger METS community included improving communication, making more detailed technical documentation available along with examples of METS instances, and identification of who was using METS for what. Face to face meetings were encouraged, especially if they could be set up with different audiences in mind ranging from METS Beginners to Implementers at various stages of development. Implementers&#8217; meetings would be especially valuable if participants brought actual situations for discussion (with and without presenters), and time were allowed for breakout sessions and problem solving.<br />
<br />
Workshop participants were made aware of forthcoming technical documentation for the METS schema being prepared by the METS Editorial Board. The documentation is due out for public input by September 30, 2006. More detailed workshop notes are available on the <a href="http://www.loc.gov/standards/mets/">METS website</a>.<br />
<br />
