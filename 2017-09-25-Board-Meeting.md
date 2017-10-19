# METS Editorial Board Annual Face-to-Face Meeting
**Organizers**: Betsy Post and Tom Habing  
**Notes**: Collaborative notes started by @MickyLindlar  
**Abstract**: The METS schema is a standard for encoding descriptive, administrative, and structural metadata regarding objects within a digital library. Topics to be discussed at this year’s annual board meeting include the development of METS Lite, METS RDF, relationship to other standards, and maintenance of the existing 1.0 schema.
The meeting is open to the public. Potential attendees include METS users and potential users, adopters of closely allied schemas, such as PREMIS and ALTO, as well as anyone with a general interest in formats that promote standards based description for the exchange of complex digital objects.
## Notes
### Public METS Editorial Board Meeting - Karin Bredenberg  
Introduction to the board meeting and the participants. Special welcome to those not on the board.
### Introduction to METS - Tobias Steinke  
Presentation based on METS overview available at: http://www.loc.gov/standards/mets/presentations/METS.ppt 
* Question: Why would you want to put binary data directly into the METS file?
    * No one in the room uses it, the problem is that you’d have to be able to decode it down the road, not really digital preservation proof
    * Someone wanted to have it in there when the standard was written
    * Use case: embed thumbnails of data you are referencing 
* Structural link section and behavior section are two sections of METS which are not frequently used
    *Behavior section which can record all of the dissemination behaviors that pertain to a digital entity or its parts was originally requested by a US university when the standard was written - turns out they don’t use it
*METS profiles are written in XML, should be versioned and describe how the elements within the file are used. Profiles can reference other profiles.
### METS XML - Karin Bredenberg
Focus of past Editorial Board Meetings
* F2F Editorial Board Meeting 2014: introduced the idea of METS 2.0 
    * The idea is the development of a METS Light version while determining that core functions of METS are OAIS compatible, still able to link to other descriptions and interoperable with other standards like OAI.ORE, BagIT, FOXML and PREMIS
    * For the past 5 years METS has released approx 1 profile a year, however, there are still many profiles out there which are not registered (e.g., Swedish Archives use Base Profile for Swedish agencies, which is not registered because it’s a base profile that can be extended; also Finish 
* F2F 2015 Editorial Board Meeting @ipres : Mets Lite/Light is definitely needed
    * Also a need for METS RDF 
* F2F 2016 Editorial Board Meeting: focus on website and spreadsheet as internal working material for elements
### F2F2017 open discussion:
* What is METS Lite/Mets Light/…
    * Starting point might be to identify not used / rarely used / often mis-understood / better covered in other standards element and get rid of those for METS lite
    * Problem is that METS has no underlying data model - unlike PREMIS
    * Other option is to restrict METS to certain use cases, e.g. digital preservation / packaging information for preservation (currently main use case at BnF), metadata for delivery
        * Identify these use cases, optimize METS for those use cases while keeping the existing METS standard
    * METS2 = METS Lite + RDF, while METS 1.xx will still be maintained
    * Many elements need to be explained / understood better - like filegroup. Why do you form filegroups?
* What are your needs?
    * Librarians need data in a certain way, archivist need data in a certain way - but if i work at an aggregator i need a format that i could use to deliver all these objects 
    * Structure of METS is very complicated - subelements with subelements with subelements
*Do you need easier reading, e.g. of Primer?
    * Yes, METS is really complicated to learn
    * One suggestion: make files on website PDF (not doc, xls)
* Examples other than the ones in the profiles?
    * Swedish National Archives, CSC Finland 
* Why don’t you register a profile?
    * Sweden: It’s not finished yet, still in the phase of discussing it with involved parties 
### METS RDF - Bertrand Caron:
* METS is really flexible, but a data model is missing - one of the reasons why Fedora moved away from METS to PCDM
    * PCDM is ontology used by Fedora, Hydra, Islandora. It’s way simpler than METS with the core classes collections, objects and files and the relationships between them.
* New PREMIS ontology will be published next month - when that happens, the work on the METS ontology can be picked up again
### METS in relation to other standards:
### Schematron and METS Best Practices - Aaron Elkiss (University of Michigan Library / HathiTrust)
* PREMIS in METS toolkit, originally developed by the  Florida Center for Library automation can validate best practices for PREmIS embedded in METS (using Schematron), convert between PREMIS and PREMIS-in-METS and characterize a file with outputs as PREMIS
* PiM Schematron validation checks if PREMIS elements are in the expected METS metadata section types (rightsMD, digiprovMD, etc.), checks that PREMIS IDREFs only reference PREMIS IDs and checks if METS references all embedded PREMIS sections
* PIM conversion between PREMIS-in-METS to PREMIS and PREMIS to PREMIS-in-METS is done via XSLT stylesheets
* Brief introduction to Schematron as ISO standard rule-based validation for XML, based on XSLT / XPath, using xsd
* PiM Tool has gone over to PREMIS editorial board
### METS in digital preservation in Finland - Juha Lehtonen
* Recommended file formats, accepted file formats for transfer, administrative and structural metadata, descriptive metadata is described in “standard portfolio”
* National METS profile is based on “standard portfolio”
* Each information package contains a METS document, a digital signature file and digital objects
* Finnish national specification describing mandatory, forbidden and optional elements for national METS profile
* Example of specification for METS Header:
    * Mandatory: CREATEDATE
    * Conditional: LASTMODDATE and RECORDSTATUS must be used, if updating existing data
* <binData> Binary data and <mdRef> in METS is forbidden in profile (amongst others)
* Descriptive MD can be repeated with at least one being from a list of allowed schemas
* At least one techMD per digital object with PREMIS required, using identifier, file format and version, fixity information, creation date of digital object, charset parameter required if file format is text (e.g. text/csv, text/xml,...)
* Separate techMD: NISO MIX (images), AudioMD (audio streams)), VideoMD (video streams), ADDML (csv files) → all those have mandatory elements defined within the profile
* Required provenance MD: creation event (PREMIS Event), Preservation plan (either mdWrap or mdRef → only instance where mdRef is allowed)
    * Preservation plan definition is currently an ongoing process, no specific notation / content defined yet
    * Q: as packages are already in the archive but the preservation plan is currently not available yet, how will you update the packages?
A: we will create an incremental package, update the data in METS/PREMIS and capture the act as an event. However, some events like checking fixity is not captured in physical metadata (METS), but in database. Focus is on being able to export that information.
Migration is an example where the information is important to capture, because we need to ask the producer for approval.
Automated processes which don’t change the file format might not be that relevant to capture physically (in METS).
    * Specification available in English: www.kdk.fi/en/digital-preservation/specifications
    * National METS schema, schematron rules and related tools on github: https://github.com/Digital-Preservation-Finland 
* The Digital Preservation Service in Finland has currently around 1mio information packages in archive, most of them come from web archiving / WARC files. METS captures information on level of WARC file with some minimal techMD information about the WARC file (no information on files within the WARC file)
* Some talk on validation of WARC:
    * JHOVE2 had sophisticated WARC module which allowed recursive capturing of techMD for all files contained within - JHOVE WARC module just captures on level of container
    * CSC used JHOVE2 for validation of WARC containers - problem was that output was bigger than WARC file
    * BnF has dropped JHOVE2 and validated WARC files using JWAT tools
### METS Best Practices - Aaron Elkiss
* A number of requirements can’t be checked by XML schema, but can be by Schematron rules, e.g.
DMDID must reference a <dmdSec>
* Other things which only schematron can check are attributes, i.e. in which context attributes should be present or absent
e.g. fptr element should have a FILEID attribute value (i.e., refer to a specific file) if it does not have a child area, par or seq element
e.g. BEGIN, (END), BETYPE are optional but all should appear if any do
* In some cases, the schema doesn’t give any guidance, these should be discussed. 
E.g. could you have an <area> with no SHAPE or BEGIN attribute? Could you have an <area> with both? 
Bertrand: yes
* GROUPID is another example which is not defined very clearly; one of those problematic elements
Bertrand: within the profiles, only time i have seen GROUPID used, it was misused
* Start at schematron rule set implementing some best practice METS requirements.
Includes Tests (in Ruby/RSpec), should validate with the METS XML schema
https://github.com/mlibrary/mets_best_practices
* Documentation on French METS profiles: http://bibnum.bnf.fr/mets
### Conclusion / Maintenance - Karin Bredenberg
* XML will by no means go away - but we do see use cases for RDF
→ from an archival view XML should be there for another 50-100 years ;-)
* METS Editorial Board has begun moving a lot of stuff to github (see links in notes above), including profiles

