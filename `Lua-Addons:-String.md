```lua
local string = require "ghostutil.lua-addons.string"
```
<sup>[See source code](https://github.com/AlsoGhostglowDev/Ghost-s-Utilities/blob/2.1/ghostutil/lua-addons/string.lua)</sup>

## split(str:String, delimeter:String) -> Array[Null[String]]
### Splits the string with the `delimeter` to a table of strings. If fails, returns an empty table
* `str`: String to split
* `delimeter`: The string that splits `str`

### Example:
```lua
string.split("i like-cats", "-")
-- returns: {"i like", "cats"}
```

## shuffle(str:String) -> String
### Shuffles the given string. If fails, returns the original string

### Example:
```lua
string.shuffle("hello world")
```

## ltrim(str:String) -> String
### Removes the spaces from the left ends. If fails, returns the original string

### Example:
```lua
string.ltrim("  krill me ")
-- returns "krill me "
```

## rtrim(str:String) -> String
### Removes the spaces from the right ends. If fails, returns the original string

### Example:
```lua
string.rtrim("  krill me ")
-- returns "  krill me"
```

## trim(str:String) -> String
### Removes the spaces from both ends. If fails, returns the original string

### Example:
```lua
string.trim("  krill me ")
-- returns "krill me"
```

## startwith(str:String, startsWith:String) -> Bool
### Checks if the given string starts with `startsWith`

## endswith(str:String, endsWith:String) -> Bool
### Checks if the given string ends with `endsWith`

### Example:
```lua
string.startswith("thisthing", "this")
-- returns true

string.endswith("thisthing", "this")
-- returns false
```