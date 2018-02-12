**Controls handled**

The following LiveCode controls are currently handled on export: 
* groups
* buttons: standard, radio, checkbox, menu
* fields: locked and unlocked
* images (img)
* scrollbars

Other controls such as graphics are not handled except by a comment UNKNOWN CONTROL including the LC reference in the HTML file.

**Embedded Simulations vs. Full Pages** 

This project can be used to design simulations which will be embedded in web pages or to design full web pages. Embedded simulations is the primary use. In an embedded simulation, all elements should be contained inside of an outer group, which I refer to in my work as a simulation frame, and which will be exported as an html div element. In the CSS file, the CSS position property for this div element should be changed from absolute to relative.

**Mobile vs. Desktop Browser Views**

LiveCode is a desktop application, so card layouts designed in this project look good in desktop web browsers. Mobile browsers are a different story. There are several factors that you need to know. 

First is that CSS pixels are different from physical pixels (LED elements in device screen). For example, an iPhone 5s screen is 640 physical pixels wide in normal orientation of the phone. However, at least in 2017, the Safari and Chrome browser viewports (what you actually see on the screen) are 980 CSS pixels wide. This project exports the size of elements in CSS pixels. 

At a zoom level of 100% (i.e., no zoom in or out), 980 CSS pixels cover a physically smaller space in a mobile browser than 980 CSS pixels in a desktop browser. The size of an element on a mobile browser appears to the user to be smaller than the size of the same element viewed by the user on a larger desktop screen. 

For simulation controls to be more easily manipulated on a mobile browser, controls should be made a larger size in this project than the default size of LiveCode controls on the desktop, even though mobile browser views can be zoomed. 

_**Also**_ read the wiki page "Responsive design," especially the lines about the meta viewport lines in the HTML head element. 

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

**HTML canvas elements** 

Represent HTML canvas elements with a button whose name starts with CANVAS. 

**Links** 

On export and import, only the href attribute of the anchor tag will be preserved, not the target attribute. 


