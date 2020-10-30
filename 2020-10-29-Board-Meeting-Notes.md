# METS meeting (2020-10-29)

* Host: Robin Wendler
* Notes: Aaron Elkiss

Attendees

* Inge Hofsink
* Tobias Steinke
* Karin Bredenberg
* Sean Mosely
* Jukka Kervinen
* Robin Wendler
* Aaron Elkiss
* Brian Tingle

## METS Webpage / Wiki

Web page updates are progressing, but very slowly. Glenn is working with
Dreamweaver, which doesn't make it easy for him to update the web page. We will
plan on moving more to the wiki. In particular, Aaron will copy the overview &
translations into the wiki and Glenn will link to them from there. The
"community building" section would move to the wiki; the technical
documentation will stay on the web page but with links to the wiki as
necessary.

Are there other standards that use external documentation? For PREMIS,
everything is still on the web page. Are there other examples of standards
where more of the documentation is external? For TS-EAS there are some parts on
the web page (e.g. EAD web page is an LoC, others are at Informatik Berlin.
PREMIS site has a different template. Glenn does updates EAD and METS. ALTO XML
mostly uses GitHub these days -- only the official schema on LoC and some other
outdated info. Most everything new is in GitHub. We could go the same route.

What are the next steps? We are sort of in limbo now - Glenn has published some
of the changes, but not the METS overview. Would look better on the wiki
anyway.

We will review the sections for the web site and indicate what could be moved
to the wiki and what must be on the web page.

## Web Page Review

Changes were staged in a Word document (in Google Docs folder) for each
section, with comments about what needs to change.

Main sections on first page: Technical Documentation vs. Community and
Additional Resources.

Most things under Community and Additional Resources can be on the wiki.
Should leave the old documentation so it doesn't break links insofar as possible.

### Registered METS Profiles

http://www.loc.gov/standards/mets/mets-profiles.html

"Index to registered METS profiles by features used" has become outdated.
There used to be an XSLT that was used to index and generate more readable
documentation for the profiles. Have not added a new profile in some time, but
the profiles added after a certain point don't have HTML. Brian wrote the XSLT
to do that in 2007? It might still be in the directory on the LoC server. When
the profile schema changed, it broke the XSLT. There is something in GitHub to
convert the profiles to HTML via a stylesheet, in
https://github.com/mets/METS-profiles, it should work for profiles version 1
and 2. Could put these generated things under mets.github.io.

### METS Implementation Registry

http://www.loc.gov/standards/mets/mets-registry.html

METS implementation registry - at one time asked for annual updates. Seems
worth asking again. PREMIS is sending out an email once a year asking for
updates and people rarely reply.

Having more up-to-date information on the wiki might help counter the
impression that METS is out of date, no longer used, etc.

Takes a lot of work to keep lists updated. Not sure it has much value as-is.
Profiles page is probably more important in that it allows people to see if
they have something more similar. But perhaps this page is more digestible than
the profiles page? More like METS archaeology with what's on there now. Could
we perhaps mark this as historical, but point to the wiki for where more modern
activity is? Projects were often run for a couple years and became stable or
not...

Might be worth looking at how many of the links still point to METS-using
systems and whether the info is still up to date, although links might be
broken yet the project is still active somewhere else. Biggest part is still
finding if the contacts are still there, but in many cases the people are still
active in the community or we have other contacts at the institution.

Could be relevant to the discussion on the future of METS. Would these
projects/repositories adopt a new version of METS? Is METS still relevant to
new repositories?

How frequently do we want to review this list / ask for updates? Is this
something we want to actively maintain, or is it primarily of historical
interest?

There are likely to be many implementations around that are missing from this
list of primarily 10-15 year old projects -- e.g.  METS arrived later for
archives than in the library world.

### Submissions/Contact Info

Are the METS registry submissions still relevant? Certainly haven't received
one in a long time. Would be useful to have a static, functional METS address
for receiving submissions, but LoC does not give out that kind of address.
Could create a gmail account for METS board. Could ask people to file issues on
GitHub, esp. since it would be attached to a wiki on a github repo anyway,
although it might not be so easy for librarians compared to sending an email.

Could we have a separate contact page with instructions rather than including
email addresses on each page?

### METS Examples

http://www.loc.gov/standards/mets/mets-examples.html

Redundant with things on profiles or implementation registry? Examples with
rendered items, example METS, links to profile. Some of these no longer work.

Perhaps don't need all three pages? Purpose seems the same for all three, but
if people have a particular interest they're maybe easier to find in the
examples since it's organized by content type. It was hard to find the actual
examples in the other two, but this is not particularly maintainable. Some of
the links that still work there (from Berkeley) are going to stop working very
soon... Should harvest the examples rather than linking externally if possible,
or could rewrite the URLs to use wayback machine URLs (if they were crawled).

Some of the links to METS files still work, but the presentation systems don't.
Question about maintenance is the same as for the implementation registry -
yearly testing and asking for updates.

Are there ways to get current examples? What is a sustainable plan for getting
them? Most of the profiles have samples in them, could extract those examples
in addition to the examples here -- the examples are not currently visible in
the HTML versions of the profiles. Re-think the profiles page to link to
complete example document for each profile separately (and perhaps the
implementation and/or content type information?)

Profile registry is probably the easiest place to start, since profiles don't
become "un-registered", we have a copy of the profile/example document, and at
least we know it was used at some point. However, some of the example METS
documents are not connected to profiles. We could put some of them on the main
documentation page (http://www.loc.gov/standards/mets/mets-schemadocs.html) as
examples with hosted versions (rather than as links to live documents). We
should make sure to validate (and review) any documents that are official
examples - schema location is outdated in some cases.

On the profile pages we could rename links to profile XML and example document
XML?

### Comparison with PREMIS web page

Most of the information on the PREMIS page is fairly static -- just the current
version & info about previous versions.

### Next Steps/Action Items

* Wait for Glenn to complete current updates
* Aaron will move METS Overview & Tutorial to wiki
* Review implementations and see which are still useful
* Review viability of XSLT for METS profiles in GitHub
* Create list of profiles / implementations / examples in GitHub Wiki?

## Email to METS list asking about tools/editors

Mail to METS list asking for editors for particular kinds of material. Looking
for something to create METS with MODS or DC and basic structure with links to
digital images. Team has little experience with METS and some basic programming
skills. No online catalogue or database for metadata import. None of the tools
on the list really create METS documents.

Are there any editors that support METS directly? Oxygen has a framework for
EAD and EAD3 connected to the schema, but not for METS.. Good XML editor should
be able to validate that.

Not really enough information about where he wants this to go. Still a data
entry problem. Most people aren't creating METS by hand, but getting some more
information might help. Generally the creation is embedded in some other tool.
Not really aware of info for MODS - normally as an export of catalog system;
probably there are but probably baked into a repository toolkit. There is at
least one profile with METS with MODS, so we could at least provide an example.
Omeka S might be an interesting platform to explore, metadata based on JSON-LD
but that might be more what he is looking for. There might have been some tools
at Berkeley along these lines (mets-gendb), but it is being retired. Question
is why he wants METS - trying to associate metadata with a structure? Need to
know the use case.

* Action item: Karin will follow up with questions about the use case and that
  we aren't really aware of standalone tools that directly do what he's asking.
Can also ask other METS users for input, but we need to provide a reply from the METS
board.

## Trello administration

What should we do with all the old cards? Can we export any useful data from
this? The results of the meetings are in the minutes, so probably not useful to
keep (at least not for very long)

You could move the old columns to an old board, if you didn't want to totally delete.

There is a print and export option (on a board list). You can also "archive" it
so it isn't completely deleted anyway.

* Action item: Archive all lists prior to two meetings before the current one

## METS Tutorial on-line? Discuss if/when/how

Boston and Amsterdam tutorials were well-received. Kyoto was more of an open
meeting - tutorial "lite" - short overview of METS followed by some discussion.

There will be at least a virtual iPRES next year.

Are there any requests/interest/demand for a virtual tutorial? There is some
interest, esp. when people hear about it at iPRES, etc. For PREMIS has been
traditional to do a tutorial at iPRES for some time, haven't done it as
consistently for METS. Had had open meetings in conjunction with DLF, but not
tutorials as much.

Online tutorial would probably be shorter than the half-day / whole-day
tutorial (or broken up into multiple pieces?). Worth discussing use cases for
METS.

Just need an account for webinars - don't need another organization to organize
it - but might help us spread the word or get more interest. Could do it with
DPC or OPF, but someone would need to be a member.

Question is - how are people wanting to use METS now? What's the target
audience? Would be nice to understand this better. What's the current use case?
Often PREMIS in METS? Is it just people wanting to build SIPs for systems that
can accept METS?

Will continue discussion next week; see if we might want to do a tutorial in
the spring.
