```lua
local outdate = require "ghostutil.outdate-handler"
```
<sup>[See source code](https://github.com/AlsoGhostglowDev/Ghost-s-Utilities/blob/2.1/ghostutil/outdate-handler.lua)</sup>

Thanks to galactic_2005 for inspiring this idea to me for GhostUtil
Check out **[PEModUtils](https://github.com/galactic2005/PEModUtils)**

## classBasedOnVersion(zeroSeven:Bool, className:String, ?doErr:Bool = true) -> String
### Returns the class (with the packages) based on said version. Psych Engine classes only, obviously
* `zeroSeven`: Should it return a class when it's above/equal to or below 0.7.0? (true is >= 0.7.0)
* `className`: The class name, the package shouldn't be included
* `doErr`: Should it print an error on fail?

### Example: 
```lua
-- >= 0.7, returns states.editors.ChartingState
debugPrint(outdate.classBasedOnVersion(true, "ChartingState"))

-- < 0.7, returns editors.ChartingState
debugPrint(outdate.classBasedOnVersion(false, "ChartingState"))
```

## addHaxeLibrary(libName:String) -> Void
### `addHaxeLibrary` but it adds the library based on the version of psych you're currently on. Psych Engine classes only, obviously
* `libName`: The class/library name, the package shouldn't be included

### Example:
```lua
-- OutdateHandler's addHaxeLibrary
-- greater than/equal to and lower than 0.7
outdate.addHaxeLibrary("CoolUtil")

-- Normal addHaxeLibrary
-- >= 0.7
addHaxeLibrary("CoolUtil", "backend")

-- < 0.7
addHaxeLibrary("CoolUtil")
```

## getPropertyFromClass(className:String, variable:String, ?allowMaps:Bool = false)
### Compatibility support for `getPropertyFromClass`
* `className`: The class' name
* `variable`: Variable to fetch
* `allowMaps`: Self-explanatory

## setPropertyFromClass(className:String, variable:String, value:Dynamic, ?allowMaps:Bool = false)
### Compatibility support for `setPropertyFromClass`
* `className`: The class' name
* `variable`: Variable to fetch
* `value`: The new value
* `allowMaps`: Self-explanatory