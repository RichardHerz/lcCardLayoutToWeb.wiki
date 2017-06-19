HTML range inputs = LiveCode scrollbar with style = scale 

In HTML the "min" value must always be less than the "max value. The relative orientation of the "min" and "max" values on the rendered web page can be changed by CSS transform rotation in the CSS file. 

In LC, the startValue may be less than or greater than the endValue. The startValue is always on the left of horizontal scales and on the top of vertical scales. The relative orientation of the min and max values on the LC card can be changed by whether startValue is > or < the endValue.

1) Horizontal ranges with min value on left, max on right 

Create these in LC with startValue < endValue (default)

Create these in HTML with min < max and no transform rotation.

2) Horizontal ranges with max value on left, min on right

Create these in LC with startValue > endValue

Create these in HTML with min < max and 180-degree css transform rotation.

3) Vertical ranges with min value on bottom, max on top

Create these in LC by making width < height and startValue > endValue

Create these in HTML with min < max and 270-degree css transform rotation

4) Vertical ranges with min value on top, max on bottom

Create these in LC by making width < height, and startValue < endValue (default)

Create these in HTML with min < max and 90-degree css transform rotation