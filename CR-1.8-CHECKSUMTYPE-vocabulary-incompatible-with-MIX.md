 Approved; add CRC32, MNP, Adler-32

I have a pretty minor comment on the MessageDigestAlgorithm in PREMIS, METS and MIX 2.0. (Actually it pertains to MIX 1.0 as well; but clearly 2.0 would be the place to make a change, if a change is indeed indicated).

In the course of doing some documentation for us at UC Berkeley, I noticed that MIX, PREMIS and METS are all out of alignment with respect to the way that they define the MessageDigestAlgorithm (= CHECKSUMTYPE attribute on <file> in METS). Both METS and MIX define a controlled vocabulary list (enumerations) to constrain the possible values.
However the METS and MIX value lists differ: the METS list is shorter and clearly now incomplete. However, I wonder if the fuller MIX list is itself current and comprehensive. (I confess that I know very little about the available message digest algorithms myself, but it appears that there are a number of variations on a digest algorithm RIPEMD as well which are represented in neither controlled vocabulary).

Even though the PREMIS data dictionary states that the MessageDigestAlgorithm "Should be taken from a controlled vocabulary", the schema does not appear to attempt to constrain the value (beyond xsd:string). My sense is that the decision not to constrain the value via the PREMIS schema is due to the recognized difficulty of maintaining a comprehensive list over time (as evidenced by the omissions from the METS controlled vocabulary for CHECKSUMTYPE). As desirable as controlled vocabularies are in many contexts, I am wondering if simply as a practical matter METS and MIX 2.0 shouldn't align themselves with the PREMIS practice with respect to MessageDigestAlgorithm.

**Requestor: Rick Beaubien**

Rick Beaubien
Software Engineer, Research and Development U.C. Berkeley Library

Contact information:

88 Herrada Rd
Santa Fe, NM 87508