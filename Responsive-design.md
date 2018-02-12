_**First**_, read the section "Mobile vs. Desktop Browser Views" on the wiki page "Designing layouts." 

Responsive design means that you detect device sizes or orientations and change element properties to improve the user's experience.

First you need to add a meta viewport line in the HTML file's head element:

```html
  <!-- THIS VIEWPORT LINE IN HTML HEAD IS KEY TO GETTING @MEDIA TO WORK ON PHONE -->
  <!-- https://www.w3schools.com/html/html_responsive.asp -->
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
```

For responsive design, to change CSS properties of elements, add an @media section to the bottom of the CSS file. For example,


```css
@media (orientation: portrait) {
  #div_simulation_3_frame {
  width: 620px;
  height: 940px;
}
```

Place controls that you want to move upon browser changes into groups. Make a copy of the original web output, move the groups in the LC card, make new output to get the new left,top locations of the moved divs, then add an @media section to the original css file with the new div locations.

Another method is to copy the original LC card to a new LC card and move the divs in the new card. The output from the new card will be exported to a new folder, and will have only the changes. These changes should be added to the @media section of the original page.

I added light blue vertical lines at CSS pixels 640px and 980px as layout guides. 

