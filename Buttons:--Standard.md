For standard buttons, consider using border-style: outset; in CSS and adding HOVER and ACTIVE commands, e.g., 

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

