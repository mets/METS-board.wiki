## Possible change for next METS 1.x release (2013)
### From the National Digital Library of Finland
#### Add some new MDTYPE values: LIDO, EN15744, EN15907  
* LIDO (Lightweight Information Describing Objects, see http://lido-schema.org/)
* EN15744 (CEN TC 372 Metadata standard EN 15744:2009 : Film identification - Minimum
set of metadata for cinematographic works, see http://filmstandards.org/)
* EN15907 (CEN TC 372 Metadata standard EN 15907:2010 : Film identification - Enhancing
interoperability of metadata: Element sets and structures, see http://filmstandards.org/)

**Discussion**

#### Add VERSION attribute to mets element

**Discussion**

#### Add PID and PIDTYPE attributes to various METS sections

**Discussion**

#### Add LANGUAGE attribute to the mdWrap element

**Discussion**

#### Modify the CREATED attribute wherever it occurs to accept partial and inaccurate dates in the EDTF format

**Discussion**
This would be a non-backward-compatible change because the EDTF format is not compatible with the xsd:dateTime data type that is currently used for this attribute.  I suspect that all parsers which currently consume METS and care about the CREATED attribute expect it to be a valid dateTime value and would have real problems when encountering an EDTF date.  For this reason I think we should reject this request as it stands.  However, there might be alternatives which are backward compatible.  For example, 