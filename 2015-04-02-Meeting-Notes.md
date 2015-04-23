METS Editorial Board<br>
Meeting Notes<br>
April 2, 2015

* Discuss and approve two new METS Profiles: Spanish and Czech<br>
After an initial technical check of the profile, the two profiles were approved. Tom will give to Nate to publish on the website
* Also discuss possibility of revising profile requirements, such as one language must be English and make REQLEVEL a mandatory attribute.<br>
--There was a discussion of whether or not the Board might want to revise the criteria for profiles. <br>
--In the past the Board has been fairly lenient but perhaps we should mandate that one language in each profile should be English. <br>
--Karin mentioned that in Sweden they have sections for English, Spanish and French. <br>
--An Asian profile in the registry could have issues with character sets.<br>
--There may be profiles already registered that don't have English<br>
--A weaker proposal would be to mandate an abstract and title in English<br>
--The group agreed that there should be an English requirement<br>
--Leah will look at the profile requirements and see what edits we need to make to put the requirement in place.<p>
--Discussed whether REQLVL should be a required attribute<br>
--It would make the profile easier to read, especially for programmers who want to know what is mandatory.<br>
--Existing profiles won't have to go back and edit but we could require it going forward.<br>
--Not changing the schema, but strongly encouraging profile creators to use the existing attribute<br>

* Announce New Working Group on METS 2.0 Use Cases - Jean-Philippe has agreed to lead a small working group to develop potential use cases for METS 2.0 that can be presented at our face-to-face meeting at iPres in November.<br>
--2 or 3 use cases - almost like METS profile <br>
--One for a book, one for a postcard, etc.<br>
--The deadline is the the conference (Nov. 2nd)<br>
--Nancy and Andreas agreed to work with Jean-Philippe, and it was suggested that Bertrand Caron might be willing to help as well<br>
--Announcement will be made on METS mailing list so others who aren't on the call can join if interested. <br>

* METS 1.x change request from Bertrand Caron of BNF to add LABEL, ORDER, ORDERLABEL (of xsd:anyAttribute) to the area element to support 3D objects (specifically globes).  May also want to add these to par and seq elements.<br>
--Jerry suggested parallel \<par\> and sequential \<seq\> sub-elements
--It was also suggested that they could use \<xsd:any\> in the \<area\> element - that would be flexible and more easily transitioned to 2.0.
--Tom will get back to Bertrand and suggest \<xsd:any\> and get his reaction. We will then go from there. If it will work for him, Tom will draft the change.

* Begin planning for the iPres conference, November 2-6, Chapel Hill, NC, USA; workshop/tutorial proposals due May 15, papers due April 12<br>
--We will have results of the 2.0 working group<br>
--Some repeats from London and some new content as well<br>
--Could almost re-use the proposal from last year<br>
--There will be lots of PREMIS people - they will also be doing a tutorial - perhaps we could do something together<br>
--Update guidelines from PREMIS 3 - using METS 1<br>
--They are in the final stages of publishing PREMIS guidelines - they will be ready around the same time as iPres.<br>
--There will be more information about hardware and operating system; also intellectual entity<br>
--Karin will share as soon as she has something<br>
--Need a small working group to put together proposal (Betsy?)<br>
--Leah will start by putting copy of the London proposal on the wiki (https://github.com/mets/wiki/wiki/Nov.-2nd-through-6th-:-iPRES-Chapel-Hill---Workshop-Proposal)<br>
--The Board will have a conference call meeting on May 14th to make final revisions, etc. and submit on the 15th.

* If time allows, discuss the PAIS METS Test Case that was submitted by Bertrand Caron of BNF.<br>
--PAIS (Producer-Archive Interface Specification) provides a standard method for packaging information objects as SIPs (Submission Information Packages).<br>
--PAIMAS - "Identifies and provides a structure for the interactions which take place between an information producer and a deposit archive. The standard covers the first stages of the ingest process defined by OAIS. It identifies the phases required for transferring information, and defines objectives, actions and expected results for each phase. It provides a methodological framework for achieving the phases and forms the basis for identifying and developing standards and technologies to support their delivery."
--Concrete instantiation of abstract concept - list of things for ingest procedures - steps and things to be aware of
--Complex; lots that is specific to only certain use cases
--Bertrand submitted a METS instantiation - should be written as a METS profile
--Everyone should take a look and respond to the METS list with any comments.

   