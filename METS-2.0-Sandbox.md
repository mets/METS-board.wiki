> :warning: This information is outdated; please see https://github.com/mets/METS-schema/blob/mets2/METS2.md for the latest information (as of 2023) on METS 2.


This page will be used for sharing ideas or proposals related to the development a new version of the METS standard. This version will be labeled 2.0 and is not required to be backward compatible with the 1.x versions. This revision, to the extent possible, should be informed by the ["Reimagining METS"](https://docs.google.com/leaf?id=0BzMhAsKzul-tMmI0YjJjZDktNzRjOS00YWZiLWI4ZDgtMzM0YTRkZjFiZjBk&hl=en&authkey=CKSY76MF>) document, the ["METS Roadmap"](http://btingle.bitbucket.org/mets2/roadmap.html), as well as other previous work by the METS Editorial Board, including outstanding revision requests.

After the August 11, 2011 meeting the Board decided to concentrate on three specific areas related to METS 2:

* [Formal Vocabulary]
* [Endorsed Profile]
* [Data Model]
* [Database approach]
There was no consensus that a new, non-backward compatible schema, XML, RDF, or otherwise, was actually needed.

----

^^ The first big question is whether a major revision to the METS standard is needed at all.
In general, should the Board be more concerned with the application of METS rather than its design? It could be argued that METS is satisfactory as it is and that what the community needs is assistance in the practicalities of creating and processing it.

This is still an open question. However, going forward in this space the assumption is that a new revision is needed.

^^ The second question is whether the revision should be evolutionary, meaning a new and improved XML-based schema, or whether it should be revolutionary, meaning an RDF, semantic-web based schema.
There are many factors you can weigh in this decision:

* The directions being taken by important peer metadata standards, such as PREMIS, MODS, etc. (XML +1)
* Maturity of respective technologies (XML +1)
* Availability of tools (XML +1)
* Knowledge level of practitioners (XML +1)
* Need for constraints (XML +1)
* Need for flexibility (RDF +1)
* Ability to be queried "as is" (RDF +1)
* Modularity or re-usability of parts of the METS document (RDF +1)
* The primary function of METS:
** Packaging (XML +1)
** Structure (XML +1)
** Relationships (RDF +1)
** Behaviors (no currently registered profile uses the behaviorSec)
* METS use in workflows
** Storage size
** Redundancy of data
* Use of standard vocabularies (RDF +1)
* METS relationship to other similar standards such as ORE, Bagit, FOXML, DIDL, WARC
* The role of profiling, machine actionable or human readable

^^ Another approach would be to consider XML and RDF as complementary.
Typically, XML is good for processing data in a workflow (validation, transformation, etc.), whereas an RDF dataset is more flexible and far more easy to query.
So one could think for instance to store METS in its XML design and to index and query it in its RDF design.
The other good thing with this approach would be to benefit from the maturity of the XML design, which would be the "basis" for recording metadata, and then build an RDF transformation of the METS XML upon it, which could be experimental at first.
