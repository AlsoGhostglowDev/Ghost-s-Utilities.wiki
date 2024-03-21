```lua
local gme = require "ghostutil.game"
```
<sup>[See source code](https://github.com/AlsoGhostglowDev/Ghost-s-Utilities/blob/2.1/ghostutil/game.lua)</sup>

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
    doTweenPosition("posTwn", "boyfriend", {
        gme.getPosition('dad').x, gme.getPosition('dad').y
    })
end
```

## noteTweenScale(tags:Array\<String\>|String, note:Int, vals:Array\<String\>|Float, duration:Float, ease:String) -> Void
### Tweens the scale of the strums and their respective notes'
* `tags`: The tags for both axis' respective functions. Used for cancelling the tween and `onTweenCompleted`. If `String` is used instead, tag will be `tag + "x" / "y"`
* `note`: 0 to 3 is the opponent's notes respectively and 4 to 7 is the player's notes respectively
* `vals`: The target values for the tween. If both values are the same, use `Float` instead.
* `duration`: The time it takes to complete the tween
* `ease`: FlxEase

# General
## setCamFilters(cam:String, filters:Array<String>, uniformValues:Array\<Array\<Dynamic\>\>)
### Sets up filters to use on the camera <span style="color:red">**(WARNING: MAY CRASH ON USAGE.)**</span>
* `cam`: Can be 'hud', 'camHUD', 'camGame', etc.
* `filters`: The list of filters you want to apply (the file name from `mods/shaders`)
* `uniformValues`: The uniform values to set on setup

### Example:
```lua
gme.setCamFilters('camGame', {'vcr', 'chromatic-aberration'}, {
    { -- vcr
        {'float', 'iTime', 0} -- {type, uniform, value}
    },
    { -- chromatic aberration
        {'float', 'strength', 0.02}
    }

    -- variables like iTime is automatically set. you just need to add the initialization (like how vcr did)
})
```

## removeCamFilters(cam:String):Void
### Pretty self-explanatory.. removes all the filters in a camera

## makeGradient(sprite:String, dimensions:Array\<Float\>|Float, colors:Array<String>, ?chunkSize:Float = 1, ?rotation:Float = 90, interpolate:Bool = true)
### Makes a gradient using FlxGradient
* `sprite`: Sprite tag
* `dimensions`: The dimensions, the width and height. If both values are equal then use `Float` instead.
* `colors`: Gradient color's
* `chunkSize`: Recommended to leave it as 1. If you want an old-styled gradient, then set the values higher :3
* `rotation`: The rotation, default to up-to-down (90)
* `interpolate`: Interpolate the colours? True uses RGB interpolation, false uses linear RGB

### Example:
```lua
makeLuaSprite('coolGrad', '', 200, 200)
gme.makeGradient('coolGrad', {400, 400}, {'FF0000', '00FF00'}) -- unpleasant gradient
setObjectCamera('coolGrad', 'hud')
addLuaSprite('coolGrad', true)
```

## makeLuaCharacter(tag:String, json:String, positions:Array\<Float\>|Float, noteType:String, isPlayer:Bool)
### Makes a new character
* `tag`: The tag so you access it using get|setVar / get|setProperty, and others later
* `json`: Character's json name
* `positions`: The positions for the character
* `noteType`: The note type that makes character sing (also detects if it's a opponent/player note based on `isPlayer` argument, notes with the noAnimation property also makes the character not sing)
* `isPlayer`: Is it a player? 

### Example:
```lua
gme.makeLuaCharacter('pico', 'pico-player', {gme.getPosition('boyfriend').x + 200, gme.getPosition('boyfriend').y + 50}, 'Pico Note', true)
```

## applyTextMarkups(tag:String, text:String, colors:Array<String>, seperators:Array<String>)
### Applies markup to a text (no shit)
* `tag`: Text object tag
* `text`: New text
* `colors`: Colors for the respective seperators
* `seperators`: Seperators for the respective colors

### Example:
```lua
gme.applyTextMarkups('scoreTxt', 'Score: &'.. getProperty('songScore') .. '& | Misses: $'.. getProperty('songMisses') ..'$', {'FFFF00', 'FF0000'}, {'&', '$'})
-- makes the scores' numbers yellow and misses' numbers red
```

## setPosition(obj:String, pos:Array\<Float\>) -> Void
### Sets the object position to the target value
* `obj`: Object
* `pos`: New position

### Example:
```lua
gme.setPosition("dad", {100, 300})
```

## getPosition(obj:String) -> Array\<x, y\>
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

## getOrigin(obj:String) -> Array\<x, y\>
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

## getObjectScale(obj:String) -> Array\<x, y\>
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
        type = "PINGPONG", -- The cool PINGPONG type
        ease = "expoOut" -- Your normal ease
    })
end
```