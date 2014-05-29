Jenn Riley (2006/12/10 to METS list):<br />
<br />
I&#39;m facing a situation now where I&#39;ve got three files representing the same content in a &#60;div&#62;. Two of these are simple &#60;area&#62;s within files, but the third is more complicated. One audio file plays for a while, then two play together, then back to a single file (all within this particular content &#60;div&#62;). What I really need to do is:<br />
<br />
(hope the formatting for this works ok)<br />
<br />
<ul>
	<li>
		div
		<ul>
			<li>
				fptr</li>
			<li>
				fptr</li>
			<li>
				fptr
				<ul>
					<li>
						seq
						<ul>
							<li>
								area</li>
							<li>
								par
								<ul>
									<li>
										area</li>
									<li>
										area</li>
								</ul>
							</li>
							<li>
								area</li>
						</ul>
					</li>
				</ul>
			</li>
		</ul>
	</li>
</ul>
... but that&#39;s not valid - &#60;par&#62; within &#60;seq&#62; isn&#39;t allowed. If there&#39;s not a definite reason for not allowing &#60;par&#62; within &#60;seq&#62;, I&#39;d find it useful if this change were made in a future version of METS. :-)<br />
<br />
METS Editorial Board <a href="METS-BOARD%40loc.gov">METS-BOARD@loc.gov</a>; on behalf of; Jerome McDonough []<br />
<br />
I have a vague memory of some people&#39;s XML software hitting a nasty wall in trying to handle the recursion of<br />
<br />
seq defines par defines seq defines par ad infinitum, but if we declare &#60;par&#62; as a type (like we&#39;ve done withseq and area) I think that should probably limit the pain somewhat.<br />
On Dec 12, 2006, at 1:32 PM, Rick Beaubien wrote:<br />
<br />
<blockquote>
	I don&#39;t think it was so much considered a bad idea as just not necessary.  However I think it really is needed to cover Jenn&#39;s examples.And it seems to me this problem has come up before, although I can&#39;t exacly recall the context.  (maybe in the course of the METS documentation effort?)Off-hand, I can&#39;t see why we shouldn&#39;t allow for &#60;par&#62; within &#60;seq&#62; -- although I wouldn&#39;t be surprised if Jerry were aware of a problem that I&#39;m missing.<br />
	Rick<br />
	<br />
	At 11:30 AM 12/12/2006, you wrote:<br />
	<blockquote>
		<blockquote>
			Hi, all -- I vaguely remember a discussion, but cannot pull up a reason right now why par within seq would be a bad idea. We might have just been trying to shake off the &#34;too flexible for its own good&#34; rap. Does anyone have a clearer memory (or current opinion) on this?<br />
			--Robin</blockquote>
	</blockquote>
</blockquote>
