Defer<br />
<br />
From the Board meeting notes:<br />
<br />
Need encoding as well as CHECKSUM &#38; CHECKSUMTYPE. Needed to verify CHECKSUM. Consider adding ENCODING attribute. Action Item: Adam will create a use case for consideration by the Board next time.<br />
<br />
The issue is that the value encoded in the CHECKSUM attribute is usually a string of hex digits, but why? Couldn&#39;t it be octal, decimal, base64 or something else. Also, a string of hex digits is not case sensitive; so any matching / processing of the value needs to take this into account.<br />
<br />
<b>Requested by Adam Farquhar</b>, <a href="mailto:Adam.Farquhar%40bl.uk">Adam.Farquhar@bl.uk</a><br />
<br />