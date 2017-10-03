_**First**_, read the section "Mobile vs. Desktop Browser Views" on the wiki page "Designing layouts." 

Responsive design means that you detect device sizes or orientations and change element properties to improve the user's experience.

For responsive design, to change layouts for mobile vs. desktop browsers, add an @media example like this 
to the bottom of CSS:


```css
@media (orientation: portrait) {
  #div_simulation_3_frame {
  width: 620px;
  height: 940px;
}
```

For responsive design, place controls that you want to move upon screen-size changes into groups. Make a copy of the original web output, move the groups in the LC card, make new output to get the new left,top locations of the moved divs, then add an @media section to the original css file with the new div locations.

Another method is to copy the original LC card to a new LC card and move the divs in the new card. The output from the new card will be exported to a new folder, and will have only the changes. These changes should be added to the @media section of the original page.


I ADDED LIGHT BLUE VERTICAL LINES AT 640px AND 980px AS MOBILE LAYOUT GUIDES

