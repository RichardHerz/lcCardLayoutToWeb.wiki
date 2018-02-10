Add a LiveCode image control and add a link to an image file on disk. The recommended place for the file is in a folder named "images" at the folder level of the HTML index.html file.

Do not import the image file into the LC stack. This link will be a full path reference to the file. After you export to HTML, you will want to make this a relative reference to, e.g., src="images/myImage.png"

On subsequent import back into the LC stack, you may need to re-edit the image file reference. 

To **animate** a static image, you can place a xxx over the static image and then animate the xxx using Javascript. 