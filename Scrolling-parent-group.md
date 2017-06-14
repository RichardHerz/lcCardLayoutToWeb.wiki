_**Under Construction**_

We want to place all LC controls in a scrolling parent group so that web pages larger than one development screen can be designed.

From experiments with the current simulation frame group, we see that the scrollbars thumbs only appear when the controls in the group lie outside the rect of the GROUP, and NOT when the controls lie outside the current LC window. 

The current simulation frame group in the robo test card appear to have their location locked >> CHECK THIS ON EXPORT & IMPORT

If I edit the CSS file and move a control outside the the rect of the simulation frame div, then import and add horiz and vert scrollbars to the simulation LC group, then the scrollbar thumbs appear. 

Want to be able to place controls outside LC framing group - during initial development in LC. 

If I shrink the LC group to be smaller than contents and smaller than the current card size, scroll thumbs appear, but can't drag control farther down. 

What about tell user that, if they want a layout larger than their max LC card size, then they should
* group all their controls in a parent group
* make sure you are editing this parent group when doing anything more to your layout
* edit the parent group properties and add h and v scrollbars **AND** lock the location of the group
* add a control desired to be off card, where this and all their other controls need to be in parent group
* edit that control's properties to set it's loc off card
* stop editing the parent group, the parent group's scroll thumb(s) will appear
* scroll the parent group to see the new control
* start editing the parent group content again
* when editing the parent group, only controls that can be seen on the current card at the current parent group scroll position can be seen and edited - to edit controls at other locations stop editing the group, scroll it, then start editing again.

The parent group needs to have its location locked (rect size locked). If not, it will automatically expand to include the control desired to be off card and you will get no scroll thumbs showing, so can't access the control. If don't lock the location of the parent group orginally, have to go back and do it **AND** set the rect to be within the LC card size and lock it. 

THIS is also what a user will have to do when export and the import that card. Unless can specify a key name like "sim frame" or "parent group" such that, on import, import script sets the size of the parent group such that it fits into the current LC card size. Probably should rename simulation frame group to something like web content frame, since may not be designing a simulation. 

What about automatically do this in a prepareLayout script
* create a parent web content frame group with h and v scrollbars
* create a locked field located far down off the current card window **OR** a button (or any control) with the kill word in it.
* put something in field like "created with lcCardLayoutToWeb at GitHub" in the locked field **OR** put nothing in it

But then have to tell user to start editing the web content frame group before adding any of their own controls... 

Maybe add a development EDIT button and tell user they have to be in the EDIT mode. The edit mode checks for presence of web content frame group and that desired properties are set, and creates and sets it if not present.

