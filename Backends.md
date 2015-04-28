So kraidGUI can be used with any engine or framework, different backends can be plugged in. For an example impleentation see [kraidGUIlove.lua](https://github.com/pfirsich/kraidGUI/blob/master/kraidGUILove.lua). If you want to implement your own, it is necessary to define the following functions:

#### gui.backend.setColor(r, g, b, a)
#### gui.backend.setColor(color)
Sets the current drawing color to the given color (each channel is in [0-255]). "a" is optional and defaults to 255. Also a table can be passed: color = {r, g, b, a} or color = {r, g, b}.

### Drawing Shapes
All coordiates are in screen coordinates.
If lineWidth is not given (i.e. nil) the shape should be drawn filled.
#### gui.backend.drawRectangle(x, y, width, height, lineWidth)
#### gui.backend.drawCircle(x, y, radius, segments, lineWidth)
segments contains the number of corners the approximaton of a circle should have.
#### gui.backend.drawPolygon(points, lineWidth)
This draws a convex and simple polygon, where points is a stream of x,y coordinates: points = {x1, y1, x2, y2, x3, y3}
#### gui.backend.text.getHeight()
Returns the total height of the font in pixels
#### gui.backend.text.getWidth(text)
Returns the width of the text given in pixels
#### gui.backend.text.draw(text, x, y)

#### gui.backend.scissorRect(x, y, width, height)
Sets the scissor rect. See [OpenGL - glScissor](https://www.opengl.org/wiki/Scissor_Test)
#### gui.backend.getTime()
Returns the time in seconds. 0 can be choosen arbitrarily.
#### gui.backend.keyDown(key)
Returns whether the given key is currently pressed. The keys are identified by strings, like so: https://www.love2d.org/wiki/KeyConstant

An interface to draw images, change mouse cursors and fonts is currently being considered.