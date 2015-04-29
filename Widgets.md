## Functions
#### gui.widgets.setDefaultParameter(name, value)
#### gui.widgets.passEvent(event, source, target)

## Classes
### Base
**Every widget is derived from Base and therefore has every property and function base.** Make sure to have a look at it!

#### Properties
* *visible*
* *enabled*
* *virtual*
* *breakout*
* *parent*
* *children*
* *type*
* *position*
* *width*
* *height*
* *hovered*
* *focused*
* *clicked*
* *theme*

#### Methods
##### Base:setParam(name, value)
##### Base:setParent(parent)
##### Base:setTheme(theme)
##### Base:setVisible(visible)
##### Base:setWidth(width)
##### Base:setHeight(height)
##### Base:setPosition(position)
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