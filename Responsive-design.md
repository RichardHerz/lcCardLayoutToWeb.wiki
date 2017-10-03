First, read the section "Mobile vs. Desktop Browser Views" on the wiki page xxx. 

For responsive design, include controls that you want to move upon screen-size changes into groups. Make a copy of the original web output, move the groups in the LC card, make new output to get the new left,top locations of the moved divs, then add an @media section to the original css file with the new div locations.

Another method is to copy the original LC card to a new LC card and move the divs in the new card. The output from the new card will be exported to a new folder, and will have only the changes. These changes should be added to the @media section of the original page.

For responsive web page, to rearrange some groups/divisions for smaller screens, add an example like this 
to bottom of CSS, making sure ID numbers _#### match original elements above
(and found max-width: didn't work with this script):

```css
@media (orientation: portrait) {
#div_simulation_3_frame {
width: 620px;
height: 940px;
}
```

I ADDED LIGHT BLUE VERTICAL LINE TO PAGE AT 640px AS MOBILE LAYOUT GUIDE

