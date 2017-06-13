I have been using the flot.js library and Javascript to plot data in web pages. This requires adding an empty group in the LiveCode card layout. This empty group will be exported as an empty HTML div element into which flot.js will display the plot.

Here are ways to add an empty group to the LiveCode card layout.

BEST WAY: Add one button the size of the group and add the word "lcCardLayoutToWeb" to the button name, 
then select and group the button and name the group. When saved to web, the button will not appear in the output. 

ALTERNATIVE is to add two small buttons to fix two opposing corners of the group. 
Add the word "lcCardLayoutToWeb" to the button names.When saved to web, the buttons will not appear in the output. 

OLD WAY & WARNING: Lock location of EMPTY group or it will go to very small size when you stop editing. 
Empty group made by adding a button to the card, select it, group it, adjust size of group and lock the location. Then can delete the button to leave empty group.