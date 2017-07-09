Here are some things to think about

**Fields**

Text in LiveCard fields will show only within the boundaries (rect) of the field. In contrast, text will overflow the boundaries of HTML fields in web pages. 

Currently, text size and locations in fields is not WYSIWYG (what you see is what you get). So do not spend a lot of time formatting text in the LiveCode card. Perhaps the biggest challenge now is to get the text size and line spacing to agree between the LiveCode IDE and the web page. We are working on this. 

The showFocusBorder of LiveCode fields is turned off automatically by the script.

**Locked Fields**

Locked fields will become paragraph (p) tags when exported to the web page. When you add these fields to the LiveCode card, in most cases you will want to **UNcheck** showBorder and showFocusBorder properties. When you mouse over these fields during development, their borders will automatically show while the mouse is within their rect.

**Unlocked Fields**

Unlocked fields will become input fields when exported to the web page. When you add these fields to the LiveCode card, in most cases you will want to **check showBorder** and UNcheck showFocusBorder properties. 

**Images** 

Add a LiveCode image control and add a link to an image file on disk. The recommended place for the file is in a folder named "images" at the folder level of the HTML index.html file. 

Do not import the image file into the LC stack. This link will be a full path reference to the file. After you export to HTML, you will want to make this a relative reference to, e.g., src="images/myImage.png"

On subsequent import, you may need to re-edit the image file referenc.

**HTML canvas elements** 

Represent HTML canvas elements with a button whose name starts with CANVAS. 

**Links** 

On export and import, only the href attribute of the anchor tag will be preserved, and not the target attribute. 


