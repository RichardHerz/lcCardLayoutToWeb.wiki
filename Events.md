After a card has been exported to HTML, the user may edit the HTML to add events and associated Javascript function calls. On subsequent import into the LiveCode project, these events and function calls are saved as custom properties whose names start with "event_". Then on later export, the HTML will have retained the events and function calls. 
 
The HTML events currently listed in the constant kEventList in the IMPORT script-only stack: 
* onchange
* oninput
* onclick
* ondrag
* onmouseup 

Other event names can be added to this list in the IMPORT script. 

