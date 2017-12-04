If you create or edit an HTML file "by hand" then there are some things to be aware of if you import the file into this project. 

A control added to HTML without a unique id attribute and without a corresponding definition in a CSS file will get created in the LC card on import, but it will be placed near the top-left corner of the card and will get the properties of the active LC template for that type of LC control. 

A common situation in which this might occur would be a plain paragraph tag. 