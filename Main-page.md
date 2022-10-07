**GUSGUI is a GUI framework for Noita, with properties and behaviors similar to HTML and CSS, and with rendering like the [CSS box model](https://www.geeksforgeeks.org/css-box-model/).**
## Creating an empty GUI instance
To create a new GUI instance, import gusgui and run `gusgui.Create()`. The `Gui:Render()` function must be called once per frame, so should be placed in the `OnWorldPostUpdate` function.
 ```lua
local gusgui = dofile_once("mods/MOD-ID/PATH-TO-GUSGUI/Gui.lua")
local Gui = gusgui.Create()
function OnWorldPostUpdate()
    Gui:Render()
end
```
## Adding elements to a GUI