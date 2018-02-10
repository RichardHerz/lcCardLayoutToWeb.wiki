Add a LiveCode image control to the LC card, and add a link to an image file on disk. The recommended place for the file is in a folder named "images" at the folder level of the HTML index.html file.

Do not import the image file into the LC stack. This link will be a full path reference to the file. After you export to HTML, you will want to make this a relative reference to, e.g., src="images/myImage.png"

On subsequent import back into the LC stack, you may need to re-edit the image file reference. 

One way to **animate** a static image is by placing another element over the static image and then animate that element using Javascript. For example, we place an empty div representing the reactor contents over the image of a reactor body. Then we change the color of the div using Javascript as the reactor temperature changes during the simulation. Here is the key code:

```javascript
var el = document.querySelector("#div_PLOTDIV_reactor_contents");
el.style.backgroundColor = temperatureColor;
```
See the wiki pages "Empty groups (divs)" and "Graphics: Plots" for an explanation of why the empty div has "PLOTDIV" in its ID.