<b>Proposed change:</b><br />
Adding BETYPE, BEING and END attribute to the &#60;file&#62; and &#60;stream&#62; element. These attributes are optional.<br />
The BETYPE attribute must either have the value BYTE or IDREF<br />
<br />
<b>Description:</b><br />
A file or stream which is embedded into a file is represented by nested &#60;file&#62; file elements or by a &#60;stream&#62; element as child of a &#60;file&#62; element. As we have two different kind of files, the file containing the other file or stream is called container file. The container file is usually a zip, tar or WARC file. But it could be any container format like e.g. a TIFF file containing various images (a Multi-TIFF file).<br />
Besides pointing into binary files using byte offsets, the proposed mechanism must allow to point into XML files using XMLIDs as well.<br />
<br />
<b>Use case:</b><br />
Storing the location of a file or stream within a container in the METS file would allow to read data directly from the container without loading and parsing the whole container file, if the container format will allow this.<br />
<br />
The definition of a container file is very vague. Common container file formats are zip or tar. They had been designed tofor bundleing several files into one big file. But also content files themselves may be containers for a certain type of bytestreams. E.g. a TIFF file may actually contain various images or various manifestations of the same image (different resolutions).<br />
<br />
The container file as such may not be in the main focus of interest. The embedded files and bytestreams with their metadata are usually more important. Recording the location of a content file within a container file using byte offsets might enable to read those even if the internal structure of the container file is unknown. This might proof very valuable especially for the readablitly of new and still immature container formats such as WARC.<br />
<br />
Though the &#60;file&#62; and &#60;bytestream&#62; element are using the same attributes as the &#60;area&#62; element within the structmap, the semantics is very different. The &#60;area&#62; element is pointing to an area within a content file which actually manifests the &#60;div&#62; object. A &#60;div&#62; object is typically not a file but representing a logical or physical entity such as a column, a page, a chapter etc.<br />
Both kinds of references into a file may even be used at the same time:<br />
<br />
the file set consists of page images<br />
all page images are bundled into one container file (e.g. a TAR or ZIP file)<br />
the physical structMap defines columns<br />
the structMap contains pointers into the page image files using the area element (using XHTML coordinates defining the columns in the image file)<br />
the content file elements containing byte offsets defining the file&#39;s position within the container file.<br />
The location information in the &#60;area&#62; element and the &#60;file&#62; element are using different points of reference.<br />
<br />
<hr />
<br />
contributed by markus enders on Feb 15 5:58pm<br />
<br />
