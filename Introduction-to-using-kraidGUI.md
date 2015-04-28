Creating Widgets:
[[Widgets]] (properties available)
how to create widgets: pass named arguments, unsure about the order (because of pairs) -> only set parameters that are independent
	otherwise: multiple calls to setParam, which should also be used as often as possible
setDefaultParameter
theme as property
hovered, focused

Getting it on the screen:
update widget and all it's children (-> one parent-widget or different for multiple guis)
myGUIBaseWidget:update() (every frame)

input events (passed to all children):
sceneModeGUI:mousePressed(x, y, button)
sceneModeGUI:mouseReleased(x, y, button)

-- these are two different things, because I want every event to be completely symmetric and behave the same no matter where it was called
sceneModeGUI:pickHovered(x, y)
sceneModeGUI:mouseMove(x, y, dx, dy)

if sceneModeGUI.focused then
	sceneModeGUI.focused:textInput(text)
end

if sceneModeGUI.focused then
	sceneModeGUI.focused:keyPressed(key, isrepeat)
end

see main.lua!

sceneModeGUI:draw()
