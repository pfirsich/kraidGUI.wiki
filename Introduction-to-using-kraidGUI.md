In kraidGUI you only have to specify the GUI by creating widgets and adjusting their properties and relations (in the sense of parenting them to one another). Also you have to notify them if any input is done on them and update/draw. As a reward they notify you, if wanted, if anything happens with them.

A list of all widgets already implemented can be found here: [[Widgets]]

Every widget is derived from the Base Widget and therefore can have any properties it has. Make sure to have a look at it!

An explanation of the implemented layouters can be found here: [[Layouts]]

An example file for creating widgets and doing pretty much every thing else you can do with kraidGUI up until now can be found here: [main.lua](https://github.com/pfirsich/kraidGUI/blob/master/main.lua)

### Creating Widgets
To create a widget, you call it's constructor and pass a table with a number of keys, imitating named arguments. 
Please note that the order of setting these parameters (and calling their setters) can not be known beforehand easily, so any dependencies have to be resolved, by setting these parameters after construction using **Widget:setParam(name, value)**.
For example setting the onCollapse callback and the collapsed property is bound for desaster, since you can never be fully sure what happens. 

There is also a function to set default parameters, which will be set on construction, which is often used for setting a uniform theme (which is just a property of a widget and can be set individually for each widget):

**gui.widget.setDefaultParameter(name, value)**

### Other widget maintenance
Every function listed here sends events to the widget, which will also be passed to it's children. It therefore advised to encapsulate whole GUIs into a Base-widget (i.e. parenting it to an empty Base-Widget, see main.lua).

##### Base:update()
Needs to be called everytime the program expects the GUI to change in any way. Mostly in the mainloop or alongside draw().

##### Base:draw()

#### Input
##### Base:mousePressed(x, y, button)
##### Base:mouseReleased(x, y, button)
Have to be called everytime a mouse button is pressed or released.
Note that mousePressed also sets the **Base.focused** property of a widget, which contains the widget (if it is a child of the given widget) last clicked on.
Button-Identifier: https://www.love2d.org/wiki/MouseConstant
##### Base:mouseMove(x, y, dx, dy)
##### Base:pickHovered(x, y)
This should be called whenever the mouse moved. It determines the (topmost) currently hovered widget and sets the **Base.hovered** property of widget and it's parents if it is hovered. It is important for mousePressed to work properly!

#### Key Events
##### Base:keyPressed(key, isrepeat)
This tells the widget that a key was pressed. This does not take into account modifier keys like shift or Alt Gr. The key constants used are analogous to the ones used in löve: https://www.love2d.org/wiki/KeyConstant.
**isrepeat** indicates if the key press was a key repeat press (from holding the key for a while) or a distinct key press.
##### Base:textInput(text)
This function tells the widget that text has been entered. In contast to keyPressed, this function would send "A" instead of keyPressed("lshift") and keyPressed("a"). Also unicode text can be sent.

For the usual behaviour of GUI elements it is advised to only send these events to the currently focused widget. With myGUIBaseWidget being the base widget of the current widget, it would look like this:
```lua
if myGUIBaseWidget.focused then
	myGUIBaseWidget.focused:textInput(text)
end

[...]

if myGUIBaseWidget.focused then
	myGUIBaseWidget.focused:keyPressed(key, isrepeat)
end
```
