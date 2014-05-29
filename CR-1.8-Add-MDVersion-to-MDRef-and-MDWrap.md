add MDTypeVersion approved<br />
<br />
Many metadata schemes are versioned, and it may be useful to know the version used when processing the document. This information is already implicitly in the schemaLocation and/or namespace information (for schemas where versioning is relevant), but processors may benefit from an explicit statement of metadata version. This would go along with the MDTYPE attribute and should be optional. For instance, MODS is currently in version 3.2 and about to go to 3.3; PREMIS is in v1.1 and will soon go to 2.0<br />
<br />
<b>Requested by Rebecca S. Guenther, Library of Congress</b>, <a href="mailto:rgue%40loc.gov">rgue@loc.gov</a><br />
<br />
e) ii) Add MDVersion to MDRef and MDWrap.<br />
<br />
(1) What is the need? Why not use schema/schemaLocation.<br />
<br />
(2) Brian: add validator/validatortype to account for non-xml validation (for example wrapped MARC?)<br />
<br />
(3) Decision: Needs more discussion. Postpone decision to 1.8<br />
