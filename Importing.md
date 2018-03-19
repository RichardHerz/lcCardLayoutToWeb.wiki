Also see the wiki page here on "Editing HTML by hand." 

The import feature of this project is meant to import web pages that have previously been exported by this project. It will not handle arbitrary web pages.

Why import? After getting a web page running, you may wish to change the layout by moving, adding or deleting controls. This is convenient to do in the LiveCode IDE of the project.

In the process of getting the web page running, you may have added references to Javascript files and Javascript functions to handle events such as button clicks.

The import process here preserves those Javascript references. It will also preserve comments and script tags added to the HTML body text.

When you click the import button, you will be asked to select one HTML file and one CSS file. 

**LIMITATIONS**

* HTML attributes - when editing an HTML file for later import, you must use quotes (attrib="400") and not apostrophes (attrib='400') nor neither (attrib=400) nor spaces (attrib = "400") for import by this project - see function fGetHtmlAttribute in IMPORT script stack

* HTML events - not all HTML events are handled on import. See the Events page for the current list. This list can be extended by editing the list of events handled in the IMPORT script.

* Web links - for web links (anchor tags), only the href attribute is preserved, not others such as target.

* Images - for images, complete local file paths need to be supplied in LiveCode, whereas you will want to use a local file reference on a web server. Therefore, you will probably need to edit the image src attribute when moving files to and from the web server. 

**LiveCode - CSS property correspondence**

LC visible of group applies to group and contents <> CSS visibility of div applies to div and contents

LC blendLevel (0 opaque to 100 transparent) of group applies to group and contents <> CSS opacity (0 transparent to 1 opaque) of div applies to div and contents.

LC opaque of group applies to group area only (not contents) and shows backColor when true <> CSS background-color applies to div only (not contents) AND need to set rgba alpha to 0 for LC opaque = false (alpha = 1 for opaque = true, where alpha can be real between 0 and 1). If need to set rgba and LC backColor is empty then need to pick some rgb values to use, e.g., 255,255,255.

special CSS properties - which are ignored by CSS processor - are written on export to get better reversibility for export-import: LCthreeD, LCshowBorder, LCvScrollbar. LC threeD property affects appearance of borders. 
