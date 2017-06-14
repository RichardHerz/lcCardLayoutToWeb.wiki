Normally in laying out a card, you can only place controls in the visible area of the layout card, which is limited by the size of your development screen.

You may wish to design web pages that are larger, usually longer, than the layout card area.

These are instructions how to design web pages that are longer than the layout card area. 

1. With controls for the top of the web page laid out, select all of those controls and group them. Usually you will not group them with the development controls. 

2. Edit the properties of this parent group and check the box for vertical scrollbars (set the vScrollbar of the group to true). With "Select Group" turned off in the toolbar, double-click a control in the parent group to open the properties palette of the parent group.

3. In the properties palette of the parent group, lock the location of the parent group (set the lockloc property of the group to true). 

4. Still in the properties palette of the parent group, edit the height of the group so that its bottom edge is at or slightly above above the bottom of the layout card.

5. With "Select Group" turned off in the toolbar, select an item in the parent group and click "Edit Group" in the toolbar. 

6. Add a new control inside the parent group that you wish to be placed low on the web page. Edit its properties to set its location to approximately the desired location you wish on the web page. Use the properties palette of that control to do this, since you will not be able to drag the control lower than the bottom of the layout card.

7. Stop editing the parent group. You will see that the vertical scroll "thumb" button now appears in the scrollbar. You can click and drag the thumb in order to scroll the parent group down to see the control just added. The scroll thumb appears only appear when a control is outside the rect of the parent group, and not necessarily when a control is outside the rect of the layout card. Do not set the rect of the parent group to be larger than the rect of the layout card so that you don't "lose" a control off screen.

8. When you select and edit the parent group, you will only be able to see and edit controls visible at the current scroll setting of the parent group. To edit another area of the parent group, stop editing the parent group, scroll to view the desired controls, and then start editing the parent group again.
