Single-line text can be exported as HTML paragraphs <p> with a locked field. Unlocked fields are exported as HTML input elements. 

If you want multi-line text, create a button with TEXTDIV as the first word in the name followed by at least one more word. This will be exported as an empty HTML div element. In the CSS file for this div, you can add the property overflow: scroll or auto. 

If you add text in the HTML for this div, in order to import with this text saved, remove the word TEXTDIV in the HTML and CSS files before import. 
