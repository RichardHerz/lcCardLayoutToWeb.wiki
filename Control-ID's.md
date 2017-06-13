The CSS file that is written on export has an entry for every HTML element. Each HTML element is identified by its ID attribute. Currently, the LC control short name is used to generate the ID for export, with spaces being replaced by underscores. 

These is little or no "cascading" in the CSS file. There are no classes.

In order for this to work, each LC control must have a unique short name.

What happens if you have two or more controls with same name? Then export will write a separate listing for each of these controls. The listings will have same ID but WILL have different properties, at least in location coordinates. Import will only see the first one in the css file, unless I check for duplicates and use the last one, putting them in same location. Browser probably will only use the last one in the css file and apply those settings to all of these controls, at least putting them in same location. 

Earlier I tried adding the LC control's LC ID to the end of the short name, but trying to do this would make later import of the exported file, and subsequent export of that imported file more difficult. 

It should be easy to make sure all LC controls have a unique short name.
