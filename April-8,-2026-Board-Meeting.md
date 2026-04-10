## Attendees

* Karin Bredenberg
* Aaron Elkiss
* Glenn Gardner
* Inge Hofsink
* Juha Letonen

## iPRES 2026

Decision on acceptance of proposal for our tutorial will come June 1st.

## Call for new members

No applications yet. We will remove the deadline. iPRES may be a good time to solicit interest in membership.

## METS Guide

Juha experimented with concatenating the markdown files for the guide and converting to DOCX with pandoc. He used a lua filter with pandoc to add anchors to sections and fix links. The conversion to DOCX uses a template; then we can convert to PDF by printing using LibreOffice.
This looks pretty good; the internal links work, and the code samples look better than with the conversion to PDF via LaTeX with pandoc. Juha will open a pull request in https://github.com/mets/METS-guide with the various scripts and filters, and also fix a couple other small formatting issues.

While we can add a table of contents in the word doc this ends up empty until the file is manually opened & updated in LibreOffice. We could include an extra markdown file as the table of contents.

We approved and merged changes for adding information on validating METS with Schematron, and fixed an issue with MIME types:
* https://github.com/mets/METS-guide/pull/60
* https://github.com/mets/METS-guide/pull/58

## METS Profiles

We would still like to get a complete example of a METS 2 profile using the draft schema, but no-one has had time to work on that.

We received an enquiry about the status of METS version 2 profiles. We will respond indicating that METS version 2 is finalized, and that while we still need to work on documentation and support for the profile schema for METS version 2, the final version is unlikely to have major changes from the (draft version)[https://github.com/mets/METS-profiles/pull/4].

## Adoption of METS version 2

We discussed the adoption status of METS version 2. We know Harvard is planning to use METS 2; we've heard of some others with new implementations that are considering METS 2, and feedback that METS version 2 is easier to implement than METS 1. However, most existing implementations using METS 1 are unlikely to change to METS 2 in the near term.