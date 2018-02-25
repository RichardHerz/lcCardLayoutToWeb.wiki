Responsive design means that you detect device sizes and orientations and change element properties to improve the user's experience on their current device.

LiveCode is a desktop application, so card layouts designed in this project look and work well in desktop web browsers. Page layout in mobile browsers is more complex. There are several factors that you need to know. 

**Pixels** 

There are two types of pixels: physical pixels and page layout pixels (CSS pixels). 

Everything you see on a screen is the result of a matrix (think table of rows and columns) of physical devices or "physical pixels" (table cells) that pass or emit light of different colors and intensities. In most devices, each physical pixel will be one set of three RGB LEDs: one Red, one Blue, one Green). Different devices have different numbers of physical pixels. An iPhone 5s screen is 640 physical pixels wide by 1136 pixels high. An iPhone X is 1125x2436. An iPad Pro 12.9" is 2048x2732. My 13" Apple MacBook Pro (2011) is 1280x800. An Apple iMac Retina 5K 27" screen is 5120×2880. 

We don't layout web pages by specifying page element sizes in physical pixels. Consider what would happen if we specified element sizes in physical pixels. A button that looks and works great on an iPhone 5s would be tiny and unusable on the iMac Retina 27". 

Instead, in this project, we specify page element sizes in page layout pixels. These are the pixel sizes specified in HTML and CSS files. An alternative is to specify sizes in percents.

An element which is specified to be 80x40 page layout pixels in size will be displayed using a varying number of physical pixels depending on the device, "viewport" size and zoom level. At a scale or zoom level of 1.0, an iPhone 5s screen, which is 640 physical pixels wide, displays content 320 page layout pixels wide, with two physical pixels displaying one page layout pixel. 

**Viewport**

There can be considered to be two viewports: the layout viewport and the visual viewport. 

The layout viewport is a full web page as formatted by the browser, according to specifications in the HTML and CSS files, and with no limitation on screen size. 

The visual viewport is the section of the full page (section of the layout viewport) that the user can see at any one time, as limited by the screen size and other aspects discussed below.

Different sources on the web explain this differently, and not all use this differentiation in terms. Here are a couple good pages: [this has the differentiation in terms](https://quirksmode.org/mobile/viewports2.html), and [this doesn't but is a good reference](http://www.dre.vanderbilt.edu/~schmidt/android/android-4.0/out/target/common/docs/doc-comment-check/guide/webapps/targeting.html).

Below we use the term **viewport** to refer to the visual viewport, and **web page** to refer to the layout viewport.

The viewport of a browser can be thought of as the port or window through which you view the web page, or view part of a web page that is too large to be viewed in its entirety at any one time. For large pages that can not be seen in their entirety through the viewport, scrolling is used to view other parts of the page (moving the web page under the static viewport window).

The size of the viewport is the size of the portion of a large web page you can view at one time, as measured in in page layout (CSS) pixels. 

For browsers on **mobile devices**, the size of the viewport is a function of:

* the size of the mobile device screen, which is a function of the screen dimensions in physical pixels and the number of physical pixels allotted to a CSS pixel at display scale = 1.0, and
* the display scale or zoom level.

For browsers on **desktop devices**, the size of the viewport is a function of the two factors listed above for a mobile device **AND** is a function of the size of the browser window (net area for viewing a web page, not the total browser app window), which can be resized to be smaller than full screen.

A browser display scale of 0.5 (zoom out) allows you to view four times as much of a large web page as you can with a scale of 1.0. A display scale of 2.0 (zoom in) allows you to view one fourth as much of a large web page as you can with a scale of 1.0.

The initial display scale for a mobile device can be specified by attributes in the HTML "meta" tag. After initial page loading, the display scale (zoom) can be changed by the user. 

If no initial display scale is specified for a mobile device, the mobile browser will change the initial display scale up to a limit in order to attempt to display as much of the web page as possible. With no mobile viewport specification, on an iPhone 5s for example, a page of up to 980 CSS pixels wide will fit (can be viewed in its entire width without scrolling), which is a viewport width of 980 CSS pixels. That is a display scale of 0.327 = 320/980. Under those conditions, unless elements such as buttons are specified with page layout pixels to be larger than the default LiveCode sizes in this project, they will appear to be very small and not easily usable without zooming in (increasing the display scale) on the iPhone screen.  

A design goal is to make the entire content width of the web page to be completely in view on initial page loading. This can be done in several ways, such as specifying an initial scale other than 1.0 or, preferably, by specifying the width of page elements as percentages.

**Viewport specification**

The *mobile* viewport size and initial *mobile* display scale (no effect for desktop scale) can be specified by attributes in the HTML "meta" tag in the HTML file's head element. For example,

```html
  <!-- A VIEWPORT META LINE IN HTML HEAD IS NECESSARY FOR CSS @MEDIA TO WORK-->
  <!-- ID used to modify with Javascript after initial loading - OR EDIT HERE -->
  <meta id='meta-viewport' name='viewport' content='width=device-width'>
```

Once you have put a meta tag similar to this in the HTML file head element, you can change the page layout for different devices. That is, @media sections in the CSS file will be recognized. 

We recommend that you group all simulation elements into one outer LC group named "simFrame". Then, on export, the content width will be set to the width of group simFrame PLUS two times the left property of group simFrame, with no initial scale setting. On a mobile device, the page will load and show the entire simulation. For example,

```html
  <!-- A VIEWPORT META LINE IN HTML HEAD IS NECESSARY FOR CSS @MEDIA TO WORK -->
  <!-- ID used to modify with Javascript after initial loading - OR EDIT HERE -->
  <!-- suggest use content width = div_simFrame width + 2 * div_simFrame left, and no scale -->
  <meta id='meta-viewport' name='viewport' content='width=847'>
```  

**Change page layout for mobile** 

An @media section (rule, query) in the CSS file can be used to detect different viewport sizes and take action when a specified viewport size is detected. This is responsive design.

In order for @media sections in CSS files to be recognized, you need to have added the viewport meta tag in the HTML file head.

For example, consider a web page with two divs (two LC groups): reactor and controller. The main section of the CSS file places them side by side on desktop and mobile viewports of 641 pixels in width and larger. The @media section moves the controller div under the reactor div on desktop and mobile viewports of 640 pixels in width and smaller.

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

If the meta tag for viewport specifies an initial scale of 0.5, the initial viewport width on an iPhone 5s will be 640 CSS pixels (twice the normal, scale 1 width of 320 CSS pixels). In normal portrait orientation of the phone, the controller div will be located under the reactor div. When the phone is rotated into landscape orientation, the viewport width will be 1136 (twice the portrait height of 568) and the controller div will be located to the right of the reactor div. 

An alternate strategy is to write the main CSS for a mobile device and then use, e.g., @media(min-width: 641px) to rearrange the layout for desktop browsers (note "min" vs. "max" and "641" vs. "640"). 

There is much more that can be done with @media queries and other responsive design strategies. See resources on the web.

**Determining responsive layout changes** 

Using this project, there are a couple methods of determining the left and top placement of divs on rearrangement. In both methods, place controls that you want to move upon browser changes into LC groups. 

One method is to make a copy of the original exported web output, move the groups in the LC card, then export new output to get the new left,top locations of the moved divs, then add an @media section to the original css file with the new div locations.

Another method is to copy the original LC card to a new LC card and move the divs in the new card. The output from the new card will be exported to a new folder, and will have the changes. These changes should be added to the @media section of the original page.

I added light blue vertical lines at page layout (CSS) pixels of 320px, 640px and 980px as layout guides. 
