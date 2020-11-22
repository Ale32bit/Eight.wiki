# FileSystem

Load FileSystem library by running require("filesystem")

## Standard functions:
filesystem.open(_string_ path, _string_ mode): file handle

Mode:
* r: read
* rb: read binary
* w: write
* wb: write binary
* a: append
* ab: append binary

filesystem.makeDir(_string_ path)

filesystem.list(_string_ path): _string[]_ of files in a directory

filesystem.delete(_string_ path)

filesystem.exists(_string_ path): boolean

filesystem.getType(_string_ path): _string_ type of element in path (file for file, directory for directory)

## Extended functions
Only available in stock Lua boot

filesystem.readFile(_string_ path, __boolean_ binary)

filesystem.writeFile(_string_ path, _string_ content, _boolean_ binary)

filesystem.appendFile(_string_ path, _string_ content, _boolean_ binary)
