# GhostUtil Wiki
### Do not use 0.7.1h, It's broken!

## Quick Travel

### LUA Addons:
* [Math](https://github.com/AlsoGhostglowDev/Ghost-s-Utilities/wiki/%60Lua-Addons:-Math)
* [String](https://github.com/AlsoGhostglowDev/Ghost-s-Utilities/wiki/%60Lua-Addons:-String)
* [Table](https://github.com/AlsoGhostglowDev/Ghost-s-Utilities/wiki/%60Lua-Addons:-Table)

### Utilities:
* **[Color](https://github.com/AlsoGhostglowDev/Ghost-s-Utilities/wiki/Color)**
* **[Debug](https://github.com/AlsoGhostglowDev/Ghost-s-Utilities/wiki/Debug)**
* **[Desktop](https://github.com/AlsoGhostglowDev/Ghost-s-Utilities/wiki/Desktop)**
* **[File](https://github.com/AlsoGhostglowDev/Ghost-s-Utilities/wiki/File)**
* **[Game](https://github.com/AlsoGhostglowDev/Ghost-s-Utilities/wiki/Game)**
* **Media** - Coming Soon
* **[Modcharts](https://github.com/AlsoGhostglowDev/Ghost-s-Utilities/wiki/Modcharts)**
* **[Outdate Handler](https://github.com/AlsoGhostglowDev/Ghost-s-Utilities/wiki/Outdate-Handler)**
* **[Utility](https://github.com/AlsoGhostglowDev/Ghost-s-Utilities/wiki/Utility)**
* **[Web](https://github.com/AlsoGhostglowDev/Ghost-s-Utilities/wiki/Web)**
* **[Window](https://github.com/AlsoGhostglowDev/Ghost-s-Utilities/wiki/Window)**

### Backend:
* **[Helper](https://github.com/AlsoGhostglowDev/Ghost-s-Utilities/wiki/%60Backend:-Helper)**

## Notes
* `?param` means it's an optional parameter
* Format: `function(param1:Type|AlternativeType, ?param2:Type = DefaultValue, ?param3:Array[Type]) -> Returns`
* Error format: `(script_directory):GhostUtil: (function):(parameter): (error)`

## Solutions
### Why wont `window` work on me? (<2.0)
Try adding `window.init()` on `onCreatePost()` (or `onCreate()`)

## Wiki Info
This wiki was last updated when GhostUtil 2.1 was released.