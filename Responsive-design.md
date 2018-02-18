Responsive design means that you detect device sizes and orientations and change element properties to improve the user's experience on their current device.

LiveCode is a desktop application, so card layouts designed in this project look and work well in desktop web browsers. Page layout in mobile browsers is more complex. There are several factors that you need to know. 

**Pixels** 

There are two types of pixels: physical pixels and page layout pixels. 

Everything you see on a screen is the result of a matrix (think table of rows and columns) of physical devices - physical pixels - that pass or emit light of different colors and intensities. In most devices, each pixel will be one set of three LEDs, one blue, one red, one green). Different devices have different numbers of physical pixels. An iPhone 5s is 640 physical pixels wide by 1136 pixels high. An iPhone X is 1125x2436. An iPad Pro 12.9" is 2048x2732. My 13" Apple MacBook Pro (2011) is 1280x800. An Apple iMac Retina 5K 27" is 5120×2880. 

We don't layout web pages by specifying page element sizes in physical pixels. Consider what would happen if we used specified element sizes in physical pixels. A button that looks and works great on an iPhone 5s would be tiny and unusable on the iMac Retina 27". 

Instead, we specify page element sizes in page layout pixels. These are the pixel sizes specified in HTML and CSS files. 

An element which is specified to be 80x40 page layout pixels in size will be displayed using a varying number of physical pixels depending on the device, "viewport" size and zoom level. 

**Viewport**

To keep you on your toes, the term "viewport" has different meanings for desktop and mobile browsers.

A desktop browser's viewport is the browser window's current size on the screen (net area for viewing a web page, not the total browser app window). So the desktop viewport is the area that the user currently views, which can be resized by resizing the browser app's window. If a web page can't be seen entirely at the current viewport size, scroll bars can be used to move the web page under the viewport (browser window size). 

A mobile browser's viewport is the area occupied by the web page. The viewport may be larger or smaller than the area visible on the mobile browser's screen. 

For simple web pages, e.g., those composed of simple text paragraphs, the mobile browser formats the web page such that the viewport width (web page width) matches the screen width. Vertical scrolling can be used to see the rest of large pages. 

For more complex web pages laid out with CSS, the viewport (web page size) may be larger or smaller than the mobile screen size. In that case, for large web pages, the viewport (web page) can be moved under the visible screen with finger swipes.  

In both desktop and mobile browsers, after the page is laid out on initial loading, the view can be zoomed in or out by the user.

First is that CSS pixels are different from physical pixels (LED elements in device screen). For example, an iPhone 5s screen is 640 physical pixels wide in normal orientation of the phone. However, at least in 2017, the Safari and Chrome browser viewports (what you actually see on the screen) are 980 CSS pixels wide. This project exports the size of elements in CSS pixels. 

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

