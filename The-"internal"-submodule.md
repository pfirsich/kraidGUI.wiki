Every function/class in gui.internal is meant for being used solely inside GUI code. Most of it is helpers specific or particularly useful to kraidGUI.

## General
#### gui.internal.addTableKeys(to, from)
For every key in from: to[key] = from[key].

#### gui.internal.tableDeepCopy(tbl)
Returns a deep copy of the table passed

#### gui.internal.class(base)
This is a class generator function
...

#### gui.internal.Stack()
This is a [stack](http://en.wikipedia.org/wiki/Stack_%28abstract_data_type%29) class. It has the following methods:
* Stack:push(v)
* Stack:pop() -- returns the popped element
* Stack:top() -- returns the top element
* Stack:size() -- returns the number of elements in the stack

## Coordinate system functions
#### gui.internal.pushCanvas(x, y, w, h, breakout)

#### gui.internal.popCanvas()

#### gui.internal.origin()

#### gui.internal.toLocal(x, y)

#### gui.internal.inRect(point, rect)
returns whether the point {x, y} is in the rectangle {x, y, width, height} (true or false).

## Widget functions
#### gui.internal.callThemeFunction(widget, functionName, ...)
If the widget has a theme and this theme supports the widget and implements the function given this function is called, passing the other parameters on and returning the result.

#### gui.internal.withCanvas(rectWidgetLike, func, breakout)
This function executes the function func inside a canvas specified by rectWidgetLike.position = {x, y}, rectwidgetLike.width and rectWidgetLike.height if these properties are present. It is essentially a helper for surrounding code with pushCanvas and popCanvas (the dimensions of the canvas given by the widgets dimensions and location).