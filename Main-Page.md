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
Each GUI instance can have multiple trees of elements. The root nodes of GUI trees must be a layout element.
The following code displays text in the top left of the screen:
```lua
Gui:AddElement(gusgui.Elements.VLayout({
    margin = { top = 50, left = 50 },
    children = {gusgui.Elements.Text({
        value = "Hello, World!",
        drawBorder = true,
        drawBackground = true
    })}
}))
-- Could also be written as:
local layout = gusgui.Elements.VLayout({margin = { top = 50, left = 50 }})
Gui:AddElement(layout)
layout:AddChild(gusgui.Elements.Text({
   value = "Hello, World!",
   drawBorder = true,
   drawBackground = true,
}))
```
<img width="367" alt="image" src="https://user-images.githubusercontent.com/77560533/194572441-fd840754-cb70-4b06-b8cb-1a0449c152f0.png">