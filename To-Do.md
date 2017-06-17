* export and import backColor with fields (and any other controls that don't do this now) - try to get field export and import to use the general get-set css props functions.

* Consider adding "Designed with lcCardLayoutToWeb at github.com" to HTML at bottom of page so displays in browser. Also add notice to html and css files as comments. 
* Preserve Script tags located in the body of html. Currently these are ignored. Script tags in the html header are already preserved. Style tags are internal css code but are located in the html header, so those are currently preserved.
* Handle comments better in html and css.
* Handle more html events. Currently, I assume only (a) onchange for checkbox, radio, unlocked field (b) oninput for scrollbar, (c) onclick for standard button. But could see, e.g., using ondrag for scrollbar and mouseup for standard button. Maybe have an array of event names to check on import and export? See array I use on export for css/lc control properties. 
* Handle HTML forms.
