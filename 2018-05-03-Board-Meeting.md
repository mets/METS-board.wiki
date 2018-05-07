# Minutes

_**Attending:**_ Andreas, Bertrand, Jukka, Karin, Leah, Tobias, Tom

Minutes from the previous meeting were approved.

## Discussion Items

### XML schema for profiles to GitHub
* Tom has added the profile schema to GitHub https://github.com/mets/METS-profiles/tree/xml-lang/profile_docs

### XML schema for profiles should include xml:lang for all string elements
* Tom has created a draft-schema version 2.1 <https://github.com/mets/METS-profiles/blob/xml-lang/profile_docs/mets.profile.v2-1.xsd> with following changes:
    ** Version 2.1 (April 2018) adds the Creative Commons CC0 1.0 license.  This version also adds the xml:lang 
	attribute to more elements to make it easier to create multi-lingual profiles.  These elements were affected:
	
	*** The external_schema/name element is now repeatable and allows the xml:lang attribute
	*** The external_schema/context element now allows the xml:lang attribute
	*** The controlled_vocabularies/vocabulary/name element is now repeatable and allows the xml:lang attribute
	*** The controlled_vocabularies/vocabulary/context element now allows the xml:lang attribute	
	*** The tool/name element is now repeatable and allows the xml:lang attribute	
	*** The textSection/head complextype now allows the xml:lang attribute
* The new version will be announced in the METS mailing list for public commenting. 

### Endorsed schemas maintained by the METS Board <https://github.com/mets/METS-board/issues/25>
* Leah has started to investigate extender schemas and has created a wiki-list for board internal use to track license, owner and schema file URLs <https://github.com/mets/METS-board/wiki/Rights-status-of-external-schemas-for-use-with-METS>. The info will be added to the LoC hosted page http://www.loc.gov/standards/mets/mets-extenders.html
* So far only METSRIGHTS is identified to be maintained by METS Board.
* After investigation is completed the METS Board maintained schema files will be added to GitHub repository <https://github.com/mets/external-extender-schemas>.


### Add xsd:anyattribute to the agent/note element <https://github.com/mets/METS-board/issues/24>
* Tom has made a branch 1.12 and added any-attribute for agent/note element.
<https://github.com/mets/METS-schema/blob/Version-1.12/mets.xsd>.
* The change is announced for public commenting in the METS list.
* The issue is continued in the next meeting.

### Open issues in Github
* Tom closes ready or obsolete issues predating the Trello.
* Issue 19 xlink:type missing when using xlink:href in Primer and Overview. Leah will make changes to Primer - we will need to ask Glenn to make changes to the overview page
* Issues 17 & 18: Template for Schema change request: The old template from SocialText wiki was not found. Tom will re-engineer the template from old change requests for the next meeting. 

### Other business
* Board meeting in iPress 2018 : Karin has submitted requests to the iPress organinsing committee. The answers from reviews should come on 25th of May. Meeting issue will be covered in June Meeting.




