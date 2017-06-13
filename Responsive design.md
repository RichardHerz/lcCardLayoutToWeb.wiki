For responsive design, include controls that you want to move upon screen-size changes into groups. Make a copy of the original web output, move the groups, make new output to get the new left,top locations of the moved divs, then add an @media section to the original css file with the new div locations.

Another method is to clone the card and move the divs in the clone. However, when you clone a card, the control id numbers will differ between the clone copies. LiveCode control id's are unique within a stack. Therefore, you need to make sure the css id's in the @media section agree with the id's of those divs in the rest of the original css file. 

WARNING - BETTER TO KEEP SAME CARD BUT RENAME IT AND HAVE FOLDERS NAMED AFTER CURRENT CARD NAME 
 - If clone a card in the stack to reposition controls for smaller width screens, realize that 
the CONTROL ID NUMBERS CHANGE and, thus, the CSS ID -#### CHANGE. So just make sure to change
the -#### in the @media section to match those above and in the html. 

For responsive web page, to rearrange some groups/divisions for smaller screens, add an example like this 
to bottom of CSS, making sure ID numbers _#### match original elements above
(and found max-width: didn't work with this script):

@media (orientation: portrait) {
#div_simulation_3_frame_1154 {
width: 620px;
height: 940px;
}

I ADDED LIGHT BLUE VERTICAL LINE TO PAGE AT 640px AS MOBILE LAYOUT GUIDE

