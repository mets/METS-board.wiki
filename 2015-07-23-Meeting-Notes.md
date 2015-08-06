**Date:** July 23, 2015  
**Time:**11:00 A.M Eastern Time  
**Attending:** Bertrand, Betsy, Jukka, Karin, Leah, Nancy, Nate, Robin, Terry, Tom  

### iPRES  
* The workshop proposal was accepted and the workshop will be on Monday Nov. 2nd from 9:00-5:00
* The PREMIS Implementation Fair will be on Friday Nov. 6th from 9:00-12:00
* The Portland Common Data Model is happening and morphing - there is interest in getting someone from the PCDM group to present at the METS workshop - Andreas will be looking into it.
* Aug. 4th is the next METS 2.0 meeting
* There is a need for a topical outline for the METS Workshop - it may need to evolve once we get closer
* Use cases - there needs to be more
* It was suggested that we should develop a web page about the workshop and the iPRES organizers will link to it
* Face-to-face meeting with PREMIS group - Betsy not having success getting a response from the iPRES organizers in trying to get a venue to meet. It would work well if such a meeting could happen on Friday afternoon once the PREMIS Implementation Fair is over.
* The workshop description on the iPRES website is talking about PREMIS - Nancy will contact the organizers and point them to the wiki.
* There will be a Fedora 4 Camp in the area the following week (Betsy may attend as they are an early adopter of Hydra in a Box)
* Some worry expressed about how the workshop will be organized but there was a reminder that there is an outline on the Github page. Need to wait to get more specific after we check with PCDM people.
* At the next METS 2.0 meeting they will talk about putting together presentation - a draft model
* Are there other vendors that we should approach to participate? Betsy will contact DuraSpace

### METS 2.0
* Use cases - Bertand has one; Andreas has a couple; and Tobias and Nancy are working on one
* It would be useful to take the examples that are at the end of the existing METS profiles to develop additional use cases
* The group is taking Tom's proposal and applying it to examples to see where the difficulties emerge
* METS 2.0 xsd on Github doesn't correspond to what was discussed at London iPRES meeting
* It was estimated that a 2 hour talk/presentation is possible with what the group has now; include what a data model could look like in RDF
* Alignment with PREMIS is a major issue which is why it is important to try and put together a joint meeting
* There was discussion about loading the groups work onto Github - Bertrand needs to be made a collaborator, or if that is problematic, he will zip us his files and send to Tom. Tom recommended the Windows Github client

### Data Model Questions
* Distinctions between fileSec and structMap - there is an efficiency problem with triplestores (more than 2 billion triples - BNF) - suggestion to add to the proposal to keep the two sections separate.
* Decide whether we will say that in speaking about the METS document, every assertion comes from the digital object
* Describe hierarchy from root division - need to be able to go both up and down from there
* Document aggregates objects (pages, etc.) through filegroups
* OAI/ORE ontology could fit; maintain description of document METS document = Resource Map (ORE); differentiating between METS document and aggregation
* METS as a subclass of PREMIS - facilitate reuse of PREMIS technical metadata, properties, characteristics, checksums, etc.
* Do we need a METS class? In London some were hesitant to just use PREMIS wholesale without subclasses - what if PREMIS deprecates - a METS subclass would make separation easier. 
* One consideration is that PREMIS is for preservation and METS has other uses - this was also an issue raised in London. But the concepts are quite stable and support was expressed for using PREMIS language for file, bitstream, etc.
* Description metadata - treat it the same as any other file - equivalent concepts. If using native RDF it may make more sense to incorporate it - need to address this. We should be able to accommodate both.
* Source/Technical/Descriptive metadata - how should we distinguish? Deal with it through predicates (e.g. "has technical metadata" - slide 33 from Tom's presentation) - links to relationship vocabularies at LC
* IT dept. colleagues could use a class for agent, status about METS document
* Possible alignment between METS concept - structMap and PREMIS representation - could discuss with PREMIS group
* Andreas has posted METS example conforming to the proposal
* Create ontology from METS document - suggestions and examples 
* A slide deck with other examples would be useful - like Tom's from last year

### Other Business
* Membership - Markus hasn't replied - it will take a while for things to settle out for them - the group decided to wait rather than open a search up
* METS 1.11 just got published

