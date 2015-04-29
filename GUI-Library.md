The GUI library is a bunch of functions that have been put together for the simple purpose of making it easier on ComputerCraft programmers to create nice looking CC interfaces. If you need an example of any of the functions in action just click on them to be directed to their specific wiki page. 

[[Examples|GUI Example]]

----

*screen* = [[gui.createSet([monitor])|gui.createSet]] 

Returns a table containing all the necessary functions to create an interface. The interface will write to the monitor specified in the variable *monitor*, which must be the already wrapped to a supported peripheral object. 

----

[[screen:draw()|gui.mDraw]]

Renders out the interface information stored in *screen* to the monitor specified in gui.createSet(). The draw function renders interface objects in their stack order which is not always obvious. This is a key reason why you shouldn't have objects in the same gui set that overlap each other. Even though you can figure out exactly which one will come out on top, it's more flexible to instead use the function gui.drawLayers(...), putting the overlapping objects in different sets. 

----

idButton = [[screen:add(x, y, length, height)|gui.mAdd]]

Adds a new gui object to the table *screen*. The object will be positioned at the coordinates (*x*, *y*), with (1, 1) being the top most part of the screen. The object will span *length* in the x direction (relative to the objects coordinates, and *height* in the y direction (Downwards). It also returns an id associated with the button just created. 

----

[[screen:rm(idbutton)|gui.mRm]]

Removes the object in the table *screen* that has the id *idbutton*. 

----

[[screen:set(idbutton, [bg], [fg], [cc])|gui.mSet]]

Changes the default settings associated with screen:add. The background color of the button is set to *bg*. The text color is set to *fg*. Although it sounds like "ComputerCraft" *cc* here sets the color the button should become when clicked. 

----

[[screen:setText(idbutton, text, x, y)|gui.mSetText]]

Sets the text that will appear within the gui object when screen:draw is executed. If the text is to long for the object length then screen:draw will error. The text that appears will be *text*. Newlines and carriage returns are not yet supported. The text will positioned at (*x*, *y*) relative to the object position. 

----

[[screen:timer(idbutton, idTime)|gui.mTimer]]

**Deprecated** 

Allows you to easily associate the gui object *idbutton* with the timer id *idTime* that you receive from executing the function os.startTimer. 

----

[[screen:repos(idbutton, x, y, l ,h)|gui.mRepos]]

Repositions the gui object with id *idbutton* to the coordinates (*x*, *y*) with the dimensions of (*l*, *h*) relative to the new coordinates. 

----

[[screen:clear()|gui.mClear]]

Clears out all objects stored in the gui set *screen*. 

Note: It leaves all the functions inside the set and the set is still in working condition and can be rebuilt. 

----

[[screen:checkSet(event, [wait])|gui.mCheckSet]]

Checks the gui set *screen* for a gui object that has a location associated with *event*, which is supposed to be a click event. *event* must be the unmodified event packed into a table. If it succeeds, it sets the object's clicked value to true and returns true with the object's id. 

----

[[screen:checkTime(alarm)|gui.mCheckTime]]

Compares the alarm id *alarm* to see if it's associated with any of the gui object inside the set *screen*. If it succeeds in finding a match, it will set the matched object's clicked value to false and returns true. 

----

[[screen:img(image, x, y)|gui.mImg]]

Unfinished/Not Working: Load the image *image* using the codec API. The image will be placed at the coordinates (*x*, *y*). 

----

[[gui.drawLayers(...)|gui.mDrawLayers]]

Uses the above function screen.draw in order to draw multiple layers of objects. The layers will be drawn in order they appear in the arguments field. 