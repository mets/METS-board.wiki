## Possible change for METS 1.10 release (2013)
### From the National Digital Library of Finland
[Original Request from NDL Finland](https://github.com/mets/wiki/blob/master/ChangeRequests/NDL-Finland-METS-changes.pdf)
#### Add some new MDTYPE values: LIDO, EN15744, EN15907  
* LIDO (Lightweight Information Describing Objects, see http://lido-schema.org/)
* EN15744 (CEN TC 372 Metadata standard EN 15744:2009 : Film identification - Minimum
set of metadata for cinematographic works, see http://filmstandards.org/)
* EN15907 (CEN TC 372 Metadata standard EN 15907:2010 : Film identification - Enhancing
interoperability of metadata: Element sets and structures, see http://filmstandards.org/)

**Discussion**

#### Add VERSION attribute to mets element

**Discussion**
While having a VERSION attribute might be useful, there are at least a couple alternatives that could be used to indicate to which version of METS a specific document conforms.  One is to use the optional and standard xsi:schemaLocation attribute to reference a specific version of the METS schema.  Currently the latest METS schema is always avaialble at http://www.loc.gov/standards/mets/mets.xsd.  However, all previous versions of the schema are also available at specific URLs, such as http://www.loc.gov/standards/mets/version18/mets.xsd.  Thus, to indicate that a METS document conforms to a specific version you could add this attribute to the root mets element:

`xsi:schemaLocation="http://www.loc.gov/METS/ http://www.loc.gov/standards/mets/version18/mets.xsd"`

Another method used to specify a specific version of METS is via a profile.  A METS profile may require a specific version of METS, by specifying a specific profile the METS document is in essence declaring that it conforms to a specific version of METS.

One other factor to consider is that since all 1.x schema are backward-compatible with documents that conform with earlier 1.x schema, a sophisticated parser could query for certain elements or attributes in a document to determine which version of the METS schema it complies with.  NOTE:  This might make 

#### Add PID and PIDTYPE attributes to various METS sections

**Discussion**

#### Add LANGUAGE attribute to the mdWrap element

**Discussion**

#### Modify the CREATED attribute wherever it occurs to accept partial and inaccurate dates in the EDTF format

**Discussion**
This would be a non-backward-compatible change because the EDTF format is not compatible with the xsd:dateTime data type that is currently used for this attribute.  I suspect that all parsers which currently consume METS and care about the CREATED attribute expect it to be a valid dateTime value and would have real problems when encountering any other value.  For this reason I think we should reject this request as it stands.  However, there might be alternatives which are backward compatible.  For example, the addition of an EDTF-CREATED attribute which accepts EDTF formatted dates.  Another better possibility is a FREEFORM-CREATED attribute with the same semantics as CREATED but which accepts any string, and to go along with it FREEFORM-CREATED-TYPE which could have some enumerated values to indicate what type of date the FREEFORM-CREATED attribute contains, such as ISO-8601, EDTF, W3CDTF, xsd:dateTime, etc.  I'm not thrilled with any of these suggestions, and maybe this kind of change should be deferred to the METS 2 schema overhaul.

**Questions**
Is this really the first time this request has come up?