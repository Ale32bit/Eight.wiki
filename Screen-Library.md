# Screen
The library to interact with the screen!

Load it with `require("screen")`

## Standard functions:

screen.setPixel(_int_ x, _int_ y, _byte_ r, _byte_ g, _byte_ b): _void_: Draw a pixel (Coords start from 0, 0)

screen.setSize(_int_ width, _int_ height, _int_ scale): _void_: Set window size. Scale is the pixel width

screen.getSize(): _int_ width, _int_ height, _int_ scale: Get window size

screen.setTickrate(_int_ tickrate): _void_: Set engine tickrate

screen.getTickrate(): _int_ tickrate: Get engine tickrate

screen.clear(): _void_: Clear the canvas

screen.drawRectangle(_int_ x, _int_ y, _int_ width, _int_ height, _byte_ r, _byte_ g, _byte_ b): _void_: Draw a rectangle

screen.setTitle(_string_ title): _void_: Set window title

screen.getTitle(): _string_ title: Get window title

screen.loadFont(_string_ path, _int_ size): _userdata_ font: Load a font (WIP)

screen.drawText(_userdata_ font, _string_ text, _int_ x, _int_ y, _byte_ r, _byte_ g, _byte_ b): _void_: Draw text (WIP)