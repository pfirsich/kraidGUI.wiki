## Functions
#### gui.widgets.setDefaultParameter(name, value)
#### gui.widgets.passEvent(event, source, target)

## Classes
### Base
**Every widget is derived from Base and therefore has every property and function base haas.** Make sure to have a look at it!

#### Properties
* *visible* - This is the general on/off-switch for the widget. A not visibile widget will neither be updated nor drawn, just like it's children.
* *enabled* - Not enabled widgets are often referred to as "greyed" out. They will not be updated, but will be drawn.
* *virtual* - This is the counterpart to *enabled*. *virtual* widgets will not be drawn, but updated and receive and pass events as usual.
* *breakout* - Breakout widgets will always be drawn after all other non-breakout children (i.e. be on top) and do not limit their drawable canvas to their dimensions.
* *parent*
* *children* - An array table of children. **Do not set this property yourself.** Rather set the parent (using setParam of course) of the children.
* *type* - This holds the widgets type and is always equal to the class's name. **Do not set this property yourself.**
* *position* - *= {x, y}*
* *width*
* *height*
* *hovered* - This holds the widget (if it is a child) that is currently hovered by the mouse. This is updated by *Base:pickHovered*. **Do not set this property yourself.**
* *focused* - This holds the widget (if it is a child) that is currently focused (the last one being clicked on). **Do not set this property yourself.**
* *clicked* - This is true if the widget is currently being clicked. **Do not set this property yourself.**
* *theme* - This theme can be set using *gui.getTheme(name)*.

#### Methods
##### Base:setParam(name, value)
##### Base:toTop()
##### Base:getGrandParent()
##### Base:setSubTree(key, value)

##### Base:onMouseDown(x, y, button)
##### Base:onMouseUp(x, y, button)

##### Base:update()
##### Base:draw()
##### Base:keyPressed(self, key, isrepeat)
##### Base:textInput(self, text)
##### Base:mousePressed(x, y, button)
##### Base:mouseReleased(x, y, button)
##### Base:mouseMove(x, y, dx, dy)
##### Base:pickHovered(x, y)