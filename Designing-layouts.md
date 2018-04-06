**Controls handled**

The following LiveCode controls are currently handled on export: 
* groups
* buttons: standard, radio, checkbox, menu
* fields: locked and unlocked
* images (img)
* scrollbars

Other controls such as graphics are not handled except by a comment UNKNOWN CONTROL including the LC reference in the HTML file.

**Embedded Simulations vs. Full Pages** 

The purpose of this project is to design simulations which will be embedded in web pages. In an embedded simulation, all elements should be contained inside of an outer group, which I refer to in my work as a simulation frame, and which will be exported as an HTML div element. 

An outer group named with the **special name** "simFrame" (div name div_simFrame) will the assigned the CSS position property "relative" on export. Other groups will be given the CSS position absolute on export. 

The relative position of the outer div allows the simulation to float below text added at the top of the page after export from this project. We recommend that most explanatory text appear outside the simulation frame. 

**Mobile vs. Desktop Browser Views**

Since the LiveCode IDE is a desktop app, pages designed with this project look good in a desktop browser. The same pages can be viewed and used in mobile browsers, but more work needs to be done to get pages to look and work optimally in mobile browsers. This topic deserves a page of its own. See the page **Responsive Design**.

**Fields**

Text in LiveCard fields will show only within the boundaries (rect) of the field. In contrast, text will overflow the boundaries of HTML fields in web pages. 

Currently, text size and locations in fields is not WYSIWYG (what you see is what you get). So do not spend a lot of time formatting text in the LiveCode card. Perhaps the biggest challenge now is to get the text size and line spacing to agree between the LiveCode IDE and the web page. We are working on this. 

The showFocusBorder of LiveCode fields is turned off automatically by the script.

**Locked Fields**

Locked fields will become paragraph (p) tags when exported to the web page. When you add these fields to the LiveCode card, in most cases you will want to **UNcheck** showBorder and showFocusBorder properties. When you mouse over these fields during development, their borders will automatically show while the mouse is within their rect. 

The HTML code for links or (a) tags should appear in the LC htmlText property of an LC field but may only be visible as colored text in the visible, formatted text of the field in the card, and the color may be different than link text color in a browser.

**Unlocked Fields**

Unlocked fields will become input fields when exported to the web page. When you add these fields to the LiveCode card, in most cases you will want to **check showBorder** and UNcheck showFocusBorder properties. 

**Images** 

Add a LiveCode image control and add a link to an image file on disk. The recommended place for the file is in a folder named "images" at the folder level of the HTML index.html file. 

Do not import the image file into the LC stack. This link will be a full path reference to the file. After you export to HTML, you will want to make this a relative reference to, e.g., src="images/myImage.png"

On subsequent import, you may need to re-edit the image file reference.

See the wiki page on Graphics: Images.

**HTML canvas elements** 

Represent HTML canvas elements with a button whose name starts with CANVAS followed by at least one more word. See the wiki page on Graphics: Canvas-bitmap.

**Plots**

Represent HTML divisions for data plotting with the flot.js library with a button whose name starts with PLOTDIV followed by at least one more word. See the wiki page on Graphics: Plots. 

**Links** 

On export and import, only the href attribute of the anchor tag will be preserved, not the target attribute. 


