Every function/class in gui.internal is meant for being used solely inside GUI code. Most of it is helpers specific or particularly useful to kraidGUI.

## General
#### gui.internal.addTableKeys(to, from)
For every key in from: to[key] = from[key].

#### gui.internal.tableDeepCopy(tbl)
Returns a deep copy of the table passed

#### gui.internal.class(base)
This generates a class with an optional base class.
The generated class can be instanced by calling it, which calls the class:init() method of it.
(Document static!)
For an example usage see the gui.internal.Stack class:
```lua
gui.internal.Stack = gui.internal.class()
function gui.internal.Stack:init() self.stack = {} end
function gui.internal.Stack:push(v) self.stack[#self.stack+1] = v end
function gui.internal.Stack:top() return self.stack[#self.stack] end
function gui.internal.Stack:size() return #self.stack end
function gui.internal.Stack:pop()
    local temp = self.stack[#self.stack]
    self.stack[#self.stack] = nil
    return temp
end

[...]

gui.internal.canvasStack = gui.internal.Stack()
gui.internal.canvasStack:push({origin = {0,0}, scissor = {0,0,w,h}})
```

#### gui.internal.Stack
This is a [stack](http://en.wikipedia.org/wiki/Stack_%28abstract_data_type%29) class. It has the following methods:
* Stack:push(v)
* Stack:pop() -- returns the popped element
* Stack:top() -- returns the top element
* Stack:size() -- returns the number of elements in the stack
It can be instanced by calling the class:
```lua
myStackForStuff = gui.internal.Stack()
myStackForStuff:push("bananas")
print(myStackForStuff:pop())
```

## Coordinate system functions
Every event or function called for every widget will always be in local coordinates. A single never really knows where exactly it is, but rather where it is in relation to it's parent widget. Modifying this current local coordinate system happens using these functions:

#### gui.internal.pushCanvas(x, y, width, height, breakout)
This pushes a new canvas at the position x, y local to the parent widget. This also calls gui.backend.scissorRect if breakout unset or false, limiting the drawable region of the screen to the current canvas. If breakout is true, the coordinate system changes it's origin, but does not limit drawing to any region of the screen.

#### gui.internal.popCanvas()
This pops the topmost canvas.

#### gui.internal.origin()
This returns the origin of the current canvas in screen coordinates.

#### gui.internal.toLocal(x, y)
This transforms a point from screen coordinates to the current canvas (e.g. when passing mouse coordinates to event functions)

#### gui.internal.inRect(point, rect)
returns whether the point {x, y} is in the rectangle {x, y, width, height} (true or false).

## Widget functions
#### gui.internal.callThemeFunction(widget, functionName, ...)
If the widget has a theme and this theme supports the widget and implements the function given this function is called, passing the other parameters on and returning the result.

#### gui.internal.withCanvas(rectWidgetLike, func, breakout)
This function executes the function func inside a canvas specified by rectWidgetLike.position = {x, y}, rectwidgetLike.width and rectWidgetLike.height if these properties are present. It is essentially a helper for surrounding code with pushCanvas and popCanvas (the dimensions of the canvas given by the widgets dimensions and location).