```lua
local file = require "ghostutil.file"
```
<sup>[See source code](https://github.com/AlsoGhostglowDev/Ghost-s-Utilities/blob/2.1/ghostutil/file.lua)</sup>

## getFileContent(file:String, root:String, ?usingModFolder:Bool) -> String
### Gets the content of a file
* `file`: The file to fetch (with extension)
* `root`: The root. (**mods/textfiles**/file.txt). For the absolute root (starts from **PsychEngine**) use "" or "./"
* `usingModFolder`: If the file is located in the mods folder (remove `mods` from `root` if this is true)

### Example:
```lua
function onCreatePost()
    -- prints the content of the file from **mods/readme.txt**
    debugPrint(file.getFileContent("readme.txt", "", true))
end
```