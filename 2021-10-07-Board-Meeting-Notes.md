# METS Board Meeting 2021-10-07

## Attendees

* Karin Bredenberg (host)
* Aaron Elkiss (notes)
* Tobias Steinke
* Juha Lehtonen

## iPRES Tutorial

Tutorial has been rescheduled and shortened to 1.5 hours. It is no longer in the
middle of the night CEST (but it is now in the middle of the night in US time zones). 
The PREMIS tutorial is after the METS tutorial.

Presentation will be sent to iPRES in the middle of next week.

## METS web page

Acknowledgement for Jerome McDonough is up onj the web page.

Nate and Karin will re-do the work for the changes to be in txt format. It was
as word document. The word document had images that could aid in
understanding what needed to be updated, but now we need to make all the images
into text. Karin is making additional updates as well - for example giving direct
link to COPTR instead of listing the tools.

In the future, Nate may be able to update the web pages as well, but we should
still focus on making the LoC web page static so that we don't need to update
it very often.

PREMIS is also moving away from having material in LoC web page - putting up a wiki
for working documents, meeting minutes, etc. [The PREMIS github repository](https://github.com/lcnetdev/PREMIS/) is in the
LoC organization which complicates things somewhat.

## METS2 Draft Schema

There was discussion of several options to enable non-URI references:

Several options were discussed:

- continuing to use `href` -- but that conflicts with 
the definition and use of this attribute in XHTML if we allow it to just be a string
- `ref` (which EAD also uses but for internal references)
- `lref` (which could look like a typo; also `l` can be hard to distinguish from `i` or `1`;
-  ultimately the consensus was to try `LOCREF` with type `xsd:string`

So the final proposal is that *all* `mdRef` elements and other elements that use `href` in METS 1 will instead use (e.g.)

```xml
<mdRef LOCTYPE="URI" LOCREF="http://whatever.example/path/to/resource" />
```

This also sidesteps the question of how to handle relative URIs. We may decide to make a recommendation on how to handle relative URIs or filesystem paths, but existing METS1 documents can map to the new scheme in a straightforward fashion: we collapse `LOCTYPE` and `OTHERLOCTYPE` as we did for other attributes with `OTHER` values and we map `xlink:href` to the new `LOCREF` attribute.

There was also discussion of whether the terminology "location" is a problem. Are people referring to things that are not locations -- perhaps URNs or DOIs that require some external resolver to locate -- but it still seemed like ultimately the intention is generally to indicate (perhaps in a system-dependent way) some method of finding an external resource. The group also did not find any suitable alternatives to the term "location".

Action item: Aaron will push a new version of the draft schema that uses LOCTYPE & LOCREF.

Transformation:

```
xlink:href -> LOCREF
LOCTYPE -> LOCTYPE if value is not OTHER
OTHERLOCTYPE -> LOCTYPE if @LOCTYPE = OTHER.
```

## METS2 White Paper

Inge has made some edits. Karin has added some comments & suggestions.

It will be helpful to go through and resolve comments the next time Inge is able to attend.

We reaffirmed the goals of the white paper -- to communicate about the changes that we are making & why we are making them.

###Next steps:

Get feedback on the planning from as many communities that use METS as
possible; analyze feedback and see how that could go in the final
schema.

We will make it clear we aren't getting rid of METS1 but don't intend to update it further. Likewise, we will make it clear that METS editorial board is designing the schema but that we welcome feedback. Specific kinds of feedback that might be useful:

For example:

- problems using or implementing METS1 that METS2 would make easier
- ways in which METS1 is used that METS2 would make harder (outside of intentionally-removed features like `behaviorSec` and `structLink` -- for which cases there is still METS1)
- whether people would see value in migrating to or implementing METS2 as proposed

After the white paper and starting to gather comments:

- Consider what METS2 means for METS profiles
- Create an XSLT transformation from METS1 to METS2
- Draft a METS primer using METS2

In the tutorial will mention that we are working on METS2 but not cover the work so far in significant detail.
