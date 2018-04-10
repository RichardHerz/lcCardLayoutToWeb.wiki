**Radio buttons**

In LiveCode, related radio buttons must be in the same group to coordinate their actions such that only one button in the group is highlighted at a time. In HTML, related radio buttons must have the same "name" attribute value in order to coordinate their action.

**Standard buttons** 

For standard buttons, consider using border-style: outset; and adding HOVER and ACTIVE commands to the CSS file.

With hover commands, the button will change as instructed when the mouse moves over the button. 

With active commands, the button will change briefly as instructed when the button is clicked. For example,

```css
#button_copyDataButton {
  position: absolute;
  left: 326px;
  top: 258px;
  width: 104px;
  height: 24px;
  visibility: visible;
  border-width: 2px;
  background-color: rgb(240,240,240);
  border-style: outset;
}

#button_runButton:hover,
#button_resetButton:hover,
#button_copyDataButton:hover {
  background-color: rgb(180,180,240);
}

/* active seemed to work only when under hover ? */

#button_runButton:active,
#button_resetButton:active,
#button_copyDataButton:active {
  background-color: rgb(255,0,0);
}
```

