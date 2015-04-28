abstrahiert engine, sodass in allem, was lua kann benutzbbar ist.
folgende funktionen: in screen coordinates
gui.backend.setColor(r, g, b, a) or table [0-255]
gui.backend.drawRectangle(x, y, w, h, lineWidth), lineWidth = nil -> filled
gui.backend.drawCircle(x, y, radius, segments, lineWidth)
gui.backend.drawPolygon(points, lineWidth) -> points = {x, y, x, y, x, y}
gui.backend.text.getHeight()
gui.backend.text.getWidth(text)
gui.backend.text.draw(text, x, y)
(no multifont yet)
(images come soon too probably)
(possibility to change mouse cursors also)
gui.backend.scissorRect(x, y, width, height)
gui.backend.getTime() -- float in s
gui.backend.keyDown(key) -- key string (lowercase), like here: https://www.love2d.org/wiki/KeyConstant