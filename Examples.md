**NOTE: [The project documentation has been moved here](http://nucular.github.io/sfxrlua/).**

This page is going to be a collection of sfxr.lua-related sample scripts and snippets. They are generally licensed in the Public Domain. Also feel free to add your own snippets.

#### Playing a random sound ####
With [Löve2D](http://love2d.org) 0.9
```lua
local sfxr = require("sfxr")

function love.load()
    local sound = sfxr.newSound()
    sound:randomize()
    sound:play()
end
```
With [lao](https://github.com/TheLinx/lao)
```lua
require("ao")
local sfxr = require("sfxr")

local driverId = ao.defaultDriverId()
local device = ao.openLive(driverId, {bits = 16, rate = 44100, channels = 1})

local sound = sfxr.newSound()
sound:randomize()

local buffer = sound:generateString()
device:play(buffer, #buffer)
```

#### Iterating over the live-generated sample data ####
```lua
local sound = sfxr.newSound()
-- v will be a floating point number between -1 and 1 in this case
for v in sound:generate() do
    -- do your stuff with v here
end
```

#### Saving and loading with the [Löve2D](http://love2d.org) file API
```lua
local sound = sfxr.newSound()
sound:randomize()
local f = love.filesystem.newFile("sound.lua")
f:open("w")
sound:save(f)
f:flush()
f:close()
```

```lua
local sound = sfxr.newSound()
local f = love.filesystem.newFile("sound.lua")
f:open("r")
sound:load(f)
f:close()
sound:play()
```