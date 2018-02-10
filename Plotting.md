I have been using the flot.js library and Javascript to plot data in web pages. Flot.js puts the plots into an empty HTML div. 

In this LiveCode stack, 

* create a button the size of the desired plot,
* set the style of the button to rectangle
* set the button name to the word "PLOTDIV" followed by a blank space and then the rest of the name

This specially named button in the LC stack will get exported to be a div element in the HTML file. 

Use the HTML ID of the plot div in your Javascript code that uses flot.js to generate the plot. 
