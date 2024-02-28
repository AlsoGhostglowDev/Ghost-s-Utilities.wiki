```lua
local gme = require "ghostutil.Game"
```
An addon to `FunkinLua`

# Tweens
## doTweenScale(tags:Array\<String\>|String, var:String, values:Array\<Float\>|Float, duration:Float, ?ease:Float) -> Void
### Tweens the object's scale
* `tags`: The tags for both axis' respective functions. Used for cancelling the tween and `onTweenCompleted`. If `String` is used instead, tag will be `tag + "scalex" / "scaley"`
* `var`: The object to tween
* `values`: The target values for the tween. If both values are the same, use `Float` instead.
* `duration`: The time it takes to complete the tween
* `ease` : FlxEase

<sup><sub>Suggested by Flain</sub></sup>
 
### Example: 
```lua
function onCreatePost()
    doTweenScale("boyfriend", "boyfriend", {2.5, 2}, 2, "elasticOut")
end

function onTweenCompleted(tag)
    if tag == "boyfriendscalex" then
        debugPrint("squishy")
    end
end
```

## doTweenPosition(tags:Array\<String\>|String, var:String, values:Array\<Float\>|Float, duration:Float, ?ease:Float) -> Void
### Tweens the position of an object
* `tags`: The tags for both axis' respective functions. Used for cancelling the tween and `onTweenCompleted`. If `String` is used instead, tag will be `tag + "x" / "y"`
* `var`: The object to tween
* `values`: The target values for the tween. If both values are the same, use `Float` instead.
* `duration`: The time it takes to complete the tween
* `ease` : FlxEase

<sup><sub>Suggested by Flain</sub></sup>

### Example:
```lua
function onCreatePost()
    doTweenPosition("ohgodno", "dad", {
        gme.getPosition("boyfriend").x + getProperty("boyfriend.offset.x") - 75,
        gme.getPosition("boyfriend").y + getProperty("boyfriend.offset.y") + getProperty("boyfriend.width") / 2.15
    })
end
```

# General
## setPosition(obj:String, pos:Array\<Float\>) -> Void
### Sets the object position to the target value
* `obj`: Object
* `pos`: New position

### Example:
```lua
gme.setPosition("dad", {100, 300})
```

## getPosition(obj:String) -> Array -> {x, y}
### Returns an object's position in a table.
* `obj`: Object

### Example:
```lua
gme.setPosition("dad", {gme.getPosition("boyfriend").x, gme.getPosition("boyfriend").y})
```

## setOrigin(obj:String, pos:Array\<Float\>) -> Void
### Sets an object's origin position
* `obj`: Object
* `pos`: New origin

### Example: Refer to [setPosition()](https://github.com/GhostglowDev/Ghost-s-Utilities/wiki/Game#setpositionobjstring-xnumber-ynumber---void)

## centerOrigin(obj:String) -> Void
### Centers an object's origin
* `obj`: Object

### Example:
```lua
centerOrigin("boyfriend")
```

## getOrigin(obj:String) -> Array -> {x, y}
### Returns the origin position of an object
* `obj`: Object

### Example: Refer to [getPosition()](https://github.com/GhostglowDev/Ghost-s-Utilities/wiki/Game#getpositionobjstring---table)

## fixShaderCoord() -> Void
### Fixes the shader coord when the game is resized

## getHealthColor(character:String) -> Color
### Color of boyfriend/dad's health color in HEX (0xAARRGGBB)
* `character`: `"dad"` or `"boyfriend"`

### Example:
```lua
setProperty("timeBar.color", gme.getHealthColor("dad"))
```

## luaInstanceExists(object:String) -> Bool
### Checks if a lua instance exists
* `object`: Lua Object

### Example:
```lua
makeLuaSprite("coolGraphic")
makeGraphic("coolGraphic", 100, 100, "FFFFFF")

-- returns true
gme.luaInstanceExists("coolGraphic")
```

## getFps() -> String
### Fetches the current FPS

## getMemory() -> Float
### Fetches the current memory in bytes

## getAccuracy() -> Float
### Fetches the current accuracy. Return -> (00.00) Decimals is limited to two digits only.

## getObjectScale(obj:String) -> Array -> {x, y} 
### scaleObject exists but how do we get the scale the fast way?
* `obj`: Object

### Example:
```lua
scaleObject("dad", 2, 2.5)

debugPrint(gme.getObjectScale("dad").x)
-- Prints 2
```

## cameraSetTarget(target:String) -> Void
### The same how `cameraSetTarget` would work in psych with the addition of focusing on girlfriend
* `target`: The target. `girlfriend` / `gf`, `bf` / `boyfriend`, `dad`

<sup><sub>Suggested by Flain</sub></sup>
 
### Examples:
```lua
function onSectionHit()
    gme.cameraSetTarget("gf")
end
```

# 0.7 Functions (for 0.6.3)

## setHealthBarColors(left:String, right:String) -> Void
### Changes the colors of the health bar
* `left`: Color for the left bar (dad)
* `right`: Color for the right bar (boyfriend)

### Example:
```lua
function onCreatePost()
    -- red - green
    gme.setHealthBarColors("FF0000", "00FF00")
end
```

## callMethod(func:String, ?args:Array\<Dynamic\>) -> Void
### Calls a method/function from the PlayState instance
* `func`: The method/function to call
* `args`: The arguments; can be as many as the function needs

### Example:
```lua
function onCreatePost()
    -- changes iconP2's (dad) icon
    gme.callMethod("iconP2.changeIcon", {"icon-pico"})
end
```

## callMethodFromClass(className:String, func:String, ?args:Array\<Dynamic\>) -> Void
### Calls a method/function from the `className` instance
* `className`: The class name. Packages is not needed.
* `func`: The method/function to call
* `args`: The arguments; can be as many as the function needs

### Example: 
```lua
function onCreatePost()
    -- does a cool
    gme.callMethodFromClass("CoolUtil", "browserLoad", {"https://youtu.be/dQw4w9WgXcQ?si=7BPLcv-bv-546MZd"})
end
```

## startTween(tag:String, var:String, values:Array\<Dynamic\>, duration:Float, ?options:Array\<Dynamic\>) -> Void
### Starts.. a tween
* `tag`: Used for cancelling the tween and onTweenCompleted()
* `var`: The variable / object to tween
* `values`: The target values
* `duration`: The time it takes to complete the tween
* `options`: Tween Type, Eases, Start delay, Loop delay, onUpdate, and onStart and onComplete

### [**TweenOptions**](https://api.haxeflixel.com/flixel/tweens/TweenOptions.html):
* [**Tween Types**](https://api.haxeflixel.com/flixel/tweens/FlxTweenType.html)
* [**Tween Eases**](https://api.haxeflixel.com/flixel/tweens/FlxEase.html)

### TweenOptions.TweenCallbacks (onUpdate, onStart, onComplete)
Tween callbacks' arguments are a string which is the callback function in lua. It will return two parameters, first being the tag and second, the var is being tweened.

### Example:
```lua
function onCreatePost()
    startTween("bfo", "game.boyfriend", {
        x = getProperty("dad.x") + 50,
        y = getProperty("dad.y") + 65,
        alpha = 0.75
    }, 2, {
        type = "pingpong", -- The cool pingpong type
        ease = "expoOut" -- Your normal ease
    })
end
```