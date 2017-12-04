If you create or edit an HTML file "by hand" then there are some things to be aware of if you import the file into this project. 

### New controls added in HTML

A control added to HTML without a unique id attribute and without a corresponding definition in a CSS file will get created in the LC card on import, but it will be placed near the top-left corner of the card and will get the properties of the active LC template for that type of LC control. 

A common situation in which this might occur would be a plain paragraph tag added by hand to the HTML file.

Such a paragraph will become a small locked field on import. Subsequently, on export, this paragraph will acquire an id attribute and a definition in the exported CSS file, which would define it to have a fixed, small size, rather than a paragraph with an unrestricted output area. This can be corrected in the HTML file by hand by deleting the id attribute of the paragraph. 

