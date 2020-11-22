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
* r+: update (preserve)
* r+b: update binary (preserve)
* w+: update (erase)
* w+b: update binary (erase)
* a+: append update (preserve)
* a+b: append update binary (preserve)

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

## File handles

_See [Lua 5.4 Reference Manual](https://www.lua.org/manual/5.4/manual.html#6.8) for more information_

file:close()

file:flush()

file:lines(_string_ | _number_ format = `"l"`): function

file:read(_string_ | _number_ format = `"l"`): string | number

file:seek(_string_ whence = `"cur"`, _number_ offset = `0`): number

file:setvbuf(_string_ mode, _number?_ size)

file:write(…): file