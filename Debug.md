```lua
local dbg = require "ghostutil.debug"
```
<sup>[See source code](https://github.com/AlsoGhostglowDev/Ghost-s-Utilities/blob/2.1/ghostutil/debug.lua)</sup>

# Variables
* `logs`:Array[String] - Stores all the messages from debug.log
* `ver`:Array[String] - Stores both version and stage of GhostUtil in a table
* `version`:String - Current GhostUtil version
* `stage`:String - Current GhostUtil stage
* `checkForUpdates`:Bool - Show warnings when the current version of GhostUtil is outdated.

# Functions
## getLatest(key:Int) -> String
### Fetches the latest version/stage of GhostUtil
* `key`: 1 for version and 2 for stage

## getLatestVersion() -> String
### Fetches the latest version of GhostUtil

## getLatestStage() -> String
### Fetches the latest stage of GhostUtil

## checkOutdate(checkStage:Bool) -> Array[Bool, Array[String], Array[String]]
### Checks if the current GhostUtil is outdated.
* `checkStage`: Also compare the current stage?

### Returns
```lua
{
    isOutdated:Bool,
    {
        currentVersion:String,
        currentStage:String
    }, {
        latestVersion:String,
        latestStage:String
    }
}
```

## error(message:String, ?ifDebug:Bool) -> Void
### Prints out an error message (Red Debug Text)
* `message`: The error message
* `ifDebug`: Only prints the error if `luaDebugMode` is true (Default: `true`)

### Example:
```lua
function noteMiss()
    dbg.error("You suck!", false)
end
```

## warning(message:String, ?ifDebug:Bool) -> Void
### Prints out a warning message (Yellow Debug Text)
* `message`: The warning message
* `ifDebug`: Only prints the warning message if `luaDebugMode` is true (Default: `true`)

### Example:
```lua
function onGhostTap()
    dbg.warning("Stop *Ghost* Tapping", false)
end
-- Ahah, get the joke? ok ill stop.
```

## log(message:String, ?ifDebug:Bool) -> Void
### Logs the message in a table `logs`
* `message`: Message to log
* `ifDebug`: Only prints the log message if `luaDebugMode` is true (Default: `true`)

### Example:
```lua
function goodNoteHit()
    dbg.log("You gud", false)
end

function opponentNoteHit()
    debugPrint(dbg.logs())
end
```