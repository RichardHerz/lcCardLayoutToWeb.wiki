Responsive design means that you detect device sizes and orientations and change element properties to improve the user's experience on their current device.

LiveCode is a desktop application, so card layouts designed in this project look and work well in desktop web browsers. Page layout in mobile browsers is more complex. There are several factors that you need to know. 

**Pixels** 

There are two types of pixels: physical pixels and page layout pixels (CSS pixels). 

Everything you see on a screen is the result of a matrix (think table of rows and columns) of physical devices or "physical pixels" (table cells) that pass or emit light of different colors and intensities. In most devices, each physical pixel will be one set of three RGB LEDs: one Red, one Blue, one Green). Different devices have different numbers of physical pixels. An iPhone 5s screen is 640 physical pixels wide by 1136 pixels high. An iPhone X is 1125x2436. An iPad Pro 12.9" is 2048x2732. My 13" Apple MacBook Pro (2011) is 1280x800. An Apple iMac Retina 5K 27" screen is 5120×2880. 

We don't layout web pages by specifying page element sizes in physical pixels. Consider what would happen if we specified element sizes in physical pixels. A button that looks and works great on an iPhone 5s would be tiny and unusable on the iMac Retina 27". 

Instead, we specify page element sizes in page layout pixels. These are the pixel sizes specified in HTML and CSS files. 

An element which is specified to be 80x40 page layout pixels in size will be displayed using a varying number of physical pixels depending on the device, "viewport" size and zoom level. At a scale or zoom level of 1.0, an iPhone 5s screen, which is 640 physical pixels wide, displays 320 page layout pixels wide, with two physical pixels displaying one page layout pixel. 

**Viewport**

The viewport of a browser can be thought of as the port or porthole through which you view the web page, or view part of a web page that is too large to be viewed in its entirety at any one time. 

The size of the viewport is measured in terms of the size of web page you can view in page layout (CSS) pixels. 

For browsers on **mobile devices**, the size of the viewport is a function of:

* the size of the mobile device screen, which is a function of the screen dimensions in physical pixels and the number of physical pixels allotted to a CSS pixel at scale 1.0, and
* the display scale (zoom level).

For browsers on **desktop devices**, the size of the viewport is a function of the two factors listed above for a mobile device **AND** is a function of the size of the browser window, which can be shrunk smaller than full screen. 

Even though your screen has a fixed physical size, the size of the viewport can be changed by changing the scale (zoom) of the browser. A browser display scale of 0.5 allows you to view four times as much of a large web page as a scale of 1.0.

To keep you on your toes, the term "viewport" has different meanings for desktop and mobile browsers.

A desktop browser's viewport is the browser window's current size on the screen (net area for viewing a web page, not the total browser app window). So the desktop viewport is the area that the user currently views, which can be resized by resizing the browser app's window. If a web page can't be seen entirely at the current viewport size, scroll bars can be used to move the web page under the viewport (browser window size). 

A mobile browser's viewport is the area occupied by the web page as formatted by CSS specifications. The viewport may be larger or smaller than the area visible on the mobile browser's screen. 

For simple web pages, e.g., those composed of simple text paragraphs, the mobile browser formats the web page such that the viewport width (web page width) matches the screen width. Vertical scrolling can be used to see the rest of large pages. 

For more complex web pages laid out with CSS, the viewport (web page size) may be larger or smaller than the mobile screen size. In that case, for large web pages, the viewport (web page) can be moved under the visible screen with finger swipes.  

In both desktop and mobile browsers, after the page is laid out on initial loading, the "scale" of the view can be zoomed in or out by the user.

The mobile viewport size and initial zoom scale can be specified by attributes in the HTML "meta" tag. 

With no viewport specification, a page of up to 980 page layout pixels wide will fit (can be viewed in its entire width without scrolling) on an iPhone screen. Under those conditions, unless elements such as buttons are specified with page layout pixels to be larger than the default LiveCode sizes in this project, they will appear to be very small and not easily usable without zooming on the iPhone screen. 

**Viewport specification**

The mobile viewport size and initial zoom scale can be specified by attributes in the HTML "meta" tag in the HTML file's head element. For example,

```html
  <!-- THIS VIEWPORT LINE IN HTML HEAD IS KEY TO GETTING @MEDIA TO WORK ON PHONE -->
  <!-- https://www.w3schools.com/html/html_responsive.asp -->
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
```
Once you have put a meta tag similar to this in the HTML file head element, then you can change the page layout for different devices. That is, @media sections in the CSS file will be recognized. 

**Change page layout for mobile** 

An @media section (rule, query) in the CSS file can be used to detect different device sizes and take action when a device size is detected. This is responsive design.

In order for @media sections in CSS files to be recognized, you need to have added the viewport meta tag in the HTML file head.

For example, consider a web page with two divs (two LC groups): reactor and controller. The main section of the CSS file places them side by side on desktop viewports and mobile screens of 641 pixels in width and larger. The @media section moves the controller div under the reactor div on desktop viewports and mobile screens of 640 pixels in width and smaller.

```css
/* main section of CSS file */

#div_reactor {
  position: absolute;
  top: 20px;
  left: 20px;
  width: 200px;
  height: 200px;
}

#div_controller {
  position: absolute;
  top: 20px;
  left: 300px;
  width: 200px;
  height: 200px;
}

/* rest of main section */ 

/* @media section of CSS file */

@media(max-width: 640px) {
  /* change the following when the screen width is <= 640px */
  #div_controller {
    top: 300px;
    left: 20px;
  }
}
```

Place controls that you want to move upon browser changes into LC groups. Make a copy of the original web output, move the groups in the LC card, make new output to get the new left,top locations of the moved divs, then add an @media section to the original css file with the new div locations.

Another method is to copy the original LC card to a new LC card and move the divs in the new card. The output from the new card will be exported to a new folder, and will have only the changes. These changes should be added to the @media section of the original page.

I added light blue vertical lines at page layout (CSS) pixels 640px and 980px as layout guides. 
