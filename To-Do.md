* Consider adding "Designed with lcCardLayoutToWeb at github.com" to HTML at bottom of page so displays in browser. Also add notice to html and css files as comments. 
* Preserve Script tags located in the body of html. Script tags in the html header are already preserved. Style tags are internal css code but are located in the html header, so those are currently preserved.
* Handle comments better in html and css.
* Handle more html events. Currently, I assume only (a) onchange for checkbox, radio, unlocked field (b) oninput for scrollbar, (c) onclick for standard button. But could see, e.g., using ondrag for scrollbar and mouseup for standard button. Maybe have an array of event names to check on import and export? See array I use on export for css/lc control properties. 
* Add all LC controls in a scrolling parent group so that pages larger than one screen can be designed. That parent group would not be exported.
