The import feature of this project is meant to import web pages that have previously been exported by this project. It will not handle arbitrary web pages.

Why import? After getting a web page running, you may wish to change the layout by moving, adding or deleting controls. This is convenient to do in the LiveCode IDE of the project.

In the process of getting the web page running, you may have added references to Javascript files and Javascript functions to handle events such as button clicks.

The import process here preserves those Javascript references. 

When you click the import button, you will be asked to select one HTML file and one CSS file. 

A limitation in the current state of the project is that no actual Javascript code other than event function references can be located in the body tag of the HTML file. Javascript code can be located in the header tag of the HTML file. We recommend that Javascipt code should be located in external .js files that are referenced in the HTML page header. 

Another limitation is that not all HTML events are handled on import. The only events currently handled are (a) onchange for checkbox, radio, unlocked field (b) oninput for scrollbar, (c) onclick for standard button. 
