```lua
local table = require "ghostutil.lua-addons.table"
```
<sup>[See source code](https://github.com/AlsoGhostglowDev/Ghost-s-Utilities/blob/2.1/ghostutil/lua-addons/table.lua)</sup>

## indexOf(tbl:Table, val:Dynamic)
### Finds the pos of a certain value in a table. If fails, returns 0
* `tbl`: Table
* `val`: Value to find

### Example: 
```lua
local tuna = {
    "foo", "curry"
}

table.findpos(tuna, "curry")
-- returns 2
```

## exists(tbl:Table, val:Dynamic)
### Checks if a certain value in the table exists. If fails, returns false
* `tbl`: Table
* `val`: Value to check

### Example:
```lua
local cont = {"meloom", "galactic", "tbar"}
table.exists(cont, "meloom")
-- returns true
```