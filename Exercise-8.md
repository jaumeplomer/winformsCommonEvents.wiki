# How can we know if a click on a component has been done with the left key of the mouse or the right key of the mouse?

First of all you need to use the MouseClick event.  
You'll recieve an argument of the tyoe 'MouseEventArgs'.  
Then you can use this argument + . + Button (that gets which button was pressed).  
Now we have this, and we can use it to know which button of the mouse was pressed, and the results can be MouseButtons.Left or MouseButtons.Right .
