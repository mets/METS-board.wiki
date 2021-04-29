# METS Board 2020-03-11
Attending:
* Aaron Elkiss (host)
* Tobias Steinke
* Inge Hofsink
* Karin Bredenberg
* Jukka Kervinen
* Juha Lehtonen
* Robin Wendler (minutes)

# METS 2 schema draft
Aaron presented his draft

Questions: 
* From Bertrand questioning making structMap optional
* From Robin questioning making all Location types URLs
* New generic mdSec element
  * Attributes
    * Use attribute with constrained values, which is different from unconstrained use attribute in fileSec. May not be a good choice. Either unconstrain it on mdSec or use a different label for it. Recommendation: make it unconstrained but recognize practice to using values to represent the different md sections from METS 1.X
  * Should digiProv be changed to provenance, since others are not abbreviations
  * Should mdGroup have a type attribute or any other attributes? 
    * MDID, for parallelism with fileGrp? What’s the use case for an MDID IDREF on md[x] elements? Possible need to record/reference PREMIS event about changes to the metadata. Needs further investigation to see if ADMID, e.g., is currently used. Inge notes that they do use it.
    * use
    * status
  * date formats? Stick with xsd:dateTime in the draft, see if people object. EDTF or broader ISO8601?
  * What about VERSDATE attribute on fileGrp – Is it used? Implement consistently throughout schema?
  * Use consistent practice of either defining elements inline or referring to a type defined elsewhere.

# Primer or White Paper
Anyone available to work on it before the next meeting? White paper could be started based on the major proposals that seem stable. Primer needs to wait for more details to be firmed up. 
# To do
Members pick simple examples of their own METS and try mapping to the new schema draft.
