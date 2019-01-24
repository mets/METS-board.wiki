# Minutes

_**Attending:**_  Aaron, Jukka, Richard, Robin, Tobias, Tom

## Discussion Items

### Meeting times
Can we change our meeting time to be kinder to Sean (New Zealand)? Moving it earlier would be difficult for US west coast, while moving it later would be difficult for the UK and Europe. Could we compromise by scheduling every third meeting 3 hours later? Discuss further via email to get wider Board input.

### Face to face meeting for 2019
iPres is preferred. Note there will be a cap limiting attendance at iPres in Amsterdam, so register early.

### METS Rights
Robin will ask Nancy if she will transfer the rights to DLF(?) so we can CC0 them, or if she would CC0 her rights.

### New board members
Tom will reach out to both previous candidates to see if they are still interested.

### xLink updates
See issues on https://github.com/mets/METS-board/issues:
* #19: Can someone provide an example of something with xlink:href and without xlink:type that fails validation? If not, no action is needed.
* #20: The examples now appear to be correct. Aaron closed this issue.
* #28: The METS schema documentation and structure diagram still reflect v.1.9. The documentation is automatically generated. Tom will investigate other ways of generating this output. The structure diagram is generated at Berkeley, raising a 403 permissions error. Whom can we contact about that?
* #30: would adding the resourceLink attribute group (from http://www.loc.gov/standards/xlink/xlink.xsd) to mets:div cause any backwards compatibility issues?
* #31: review and revise METS overview. Aaron will send the link; Richard and Robin (and other board members) will review.
* #32: This is complete pending editing the overview. Then we post it.
* #33: Currently, smLink requires xlink:from and xlink:to, and permits several other xlink attributes, but not xlink:type. I would propose removing the xlink attributes from smLink in the METS schema and instead relying on the arcLink attribute group from http://www.loc.gov/standards/xlink/xlink.xsd, which provides a default value of 'arc' for xlink:type, but makes xlink:from and xlink:to optional, which is more in line with the XLink standard (https://www.w3.org/TR/xlink11/#xlinkattusagepat). It would be useful to have examples of smLink usage to make sure they still validate with the proposed change.
I think the implicit default value for xlink:type from http://www.loc.gov/standards/xlink/xlink.xsd _should_ mean that existing usage will still validate for all of these, but this is all kind of pending the outcome of #19 - if there are examples of elements that use one of the attribute groups from http://www.loc.gov/standards/xlink/xlink.xsd where not having an explicit xlink:type causes validation errors, then there would be backwards-compatibility issues for my recommendations for both #30 and #33.

### Calendar setup for next year
Karin to contact Brian. Is Brian still on the Board?

### iPres 2019
Think about call for papers or tutorial, possibly a joint tutorial with PREMIS. Richard would be happy to help with a tutorial. The call for contributions opens on Dec. 3; no info on when the call closes. We should take this up in January.