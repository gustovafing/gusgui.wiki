**GUSGUI is a GUI framework for Noita, with properties and behaviors similar to HTML and CSS, and with rendering like the [CSS box model](https://www.geeksforgeeks.org/css-box-model/).**

**[GUSGUI instance reference](https://github.com/ofoxsmith/gusgui/wiki/GUSGUI-instance-reference)** lists the methods and properties of a GUI instance.<br>
**[GUSGUI element list](https://github.com/ofoxsmith/gusgui/wiki/GUSGUI-element-list)** lists the different types of GUI elements.<br>
**[GUSGUI element reference](https://github.com/ofoxsmith/gusgui/wiki/GUSGUI-element-reference)** lists the methods, properties, and config options available on all element types.<br>
## Creating an empty GUSGUI instance
To create a new GUI instance, import gusgui and run `gusgui.Create()`. `gusgui.Create()` returns a **[GUSGUI instance](https://github.com/ofoxsmith/gusgui/wiki/GUSGUI-instance-reference)**. The `Gui:Render()` function must be called once per frame, so should be placed in the `OnWorldPostUpdate` function.
 ```lua
local gusgui = dofile_once("mods/MOD-ID/PATH-TO-GUSGUI/Gui.lua")
local Gui = gusgui.Create()
function OnWorldPostUpdate()
    -- Put code that modifies data every frame BEFORE Gui:Render is called
    Gui:Render()
end
```
## Adding elements to a GUI
Each GUI instance can have multiple trees of elements. The root nodes of GUI trees must be a layout element.<br> To create an element, call its constructor function. The Element constructors are in `gusgui.Elements`. Element constructors take a table of configuration options, which are listed on the GUSGUI element reference page. Config options specific to certain element types are listed on the GUSGUI element list page.<br>
**IMPORTANT: Setting an id is recommended for most elements as many functions, such as RemoveChild, search and operate based on ID value.**<br>
The following code displays text in the top left of the screen:
```lua
Gui:AddElement(gusgui.Elements.VLayout({ -- A layout element that orders its children vertically.
    id = "TextContainer" -- Set an ID for the element, which provides a way to identify it.
    margin = { top = 50, left = 50 }, --[[ The element should have a 50 pixel margin on the left and top sides. 
                                           Without the margin, this would render in the top left corner of the screen.]]
    children = { -- The elements in this array are the layouts children, and have their positions calculated by the layout element.
        gusgui.Elements.Text({ -- Renders text
          id = "SomeText",
          value = "Hello, World!", -- The text that should be displayed
          drawBorder = true, -- If the element should have a border drawn around it
          drawBackground = true -- If the element should have a black background drawn behind it.
    })}
}))
-- Could also be written as:
local layout = gusgui.Elements.VLayout({
    margin = { top = 50, left = 50 }
    id = "TextContainer",
})
Gui:AddElement(layout)
layout:AddChild(gusgui.Elements.Text({
   id = "SomeText"
   value = "Hello, World!",
   drawBorder = true,
   drawBackground = true,
}))
```
<img width="367" alt="image" src="https://user-images.githubusercontent.com/77560533/194572441-fd840754-cb70-4b06-b8cb-1a0449c152f0.png">'

## Element classes and IDs
All elements have a comma-seperated list of classes, and a unique ID, similar to HTML/CSS. It is recommended that all elements have an ID, to allow usage of search and other functions.
### Applying config to elements with a specific class
Element classes operate sequentually, meaning that the last class in a list has the highest priority, and its declarations will override any previous config declarations by other classes. For example, if a text element has classes `redText, blueText`, then the text will be blue as `blueText` is the last class in the list.
The following code shows applying config to elements with a specific class:
```lua
Gui:RegisterConfigForClass("exampleClass", {drawBorder = true, drawBackground = true}) 
-- elements with the class "exampleClass" will have a border and background, 
-- unless the individual element config overrides it by declaring drawBorder = false
```
### Searching for elements
Use `Gui:GetElementById` to find an element with a specific ID.<br>
Use `Gui:GetElementsByClass` returns an array of elements with a specific class.
## Using GUI state
GUI state is one of the more powerful features of GUSGUI. The GUI state allows for easier manipulation of element config by allowing elements to dynamically change config based on data in the Gui.state table, as well as other sources. Current supported sources are the `Gui.state` table, the Globals API, and screen width/height, as well as basic maths functions. The functions to get these bindings are methods of each gusgui instance, and are listed on the [GUSGUI instance reference](https://github.com/ofoxsmith/gusgui/wiki/GUSGUI-instance-reference) page.
### List of state bindings
#### Gui:StateValue(statePath: string)
Binds a value to the `Gui.state` table. For example, `statePath = "config/objectives/colour"` would fetch `Gui.state.config.objectives.colour`
#### Gui:GlobalValue(globalName: string)
Binds a value to a global with GlobalsGetValue()
#### Gui:ScreenWidth()
Binds a value to the current screen width
#### Gui:ScreenHeight()
Binds a value to the current screen height
#### Gui:StateAdd(a: StateTable | number, b: StateTable | number)
Calculates `a + b`. For example: `Gui:StateAdd(Gui:StateValue("some_value"), 10)` 
#### Gui:StateSubtract(a: StateTable | number, b: StateTable | number)
Calculates `a - b`. For example: `Gui:StateSubtract(Gui:StateValue("some_value"), 10)`
#### Gui:StateMultiply(a: StateTable | number, b: StateTable | number)
Calculates `a * b`.
#### Gui:StateDivide(a: StateTable | number, b: StateTable | number)
Calculates `a / b`.
#### Gui:ParentWidth(type: "inner" | "total")
Get the width of the elements parent. `type = "inner"` gets the inner width (only the content), while `type = "total"` gets the full width with padding.
#### Gui:ParentHeight(type: "inner" | "total")
Get the height of the elements parent. `type = "inner"` gets the inner height (only the content), while `type = "total"` gets the full height with padding.
#### Gui:ElemWidth(type: "inner" | "total")
Get the elements width. `type = "inner"` gets the inner width (only the content), while `type = "total"` gets the full width with padding.
#### Gui:ElemHeight(type: "inner" | "total")
Get the elements height. `type = "inner"` gets the inner height (only the content), while `type = "total"` gets the full height with padding.
### Binding an element property to GUI state or to a global value.
This code binds the text in an element to GUI state, allowing any element in the GUI to access and change it, and binds the drawBorder value to a global value.
```lua
Gui.state.textGUIState = "Some text."
Gui.state.some.subtables.drawBackground = true
local layout = gusgui.Elements.HLayout()
Gui:AddElement(layout)
layout:AddChild(gusgui.Elements.Text({
   -- Any other element can change the value easily by editing the GUI state.
   value = Gui:StateValue("textGUIState"),
   -- Any code in your mod can change this value with GlobalsSetValue()
   drawBorder = Gui:GlobalValue("draw_gui_border"),
   -- Use slashes to access subtables in gui state.
   drawBackground = Gui:StateValue("some/subtables/drawBackground")
   }))
```
### Using LayoutForEach and GUI state to generate a dynamic list of objectives.
This code shows how a simple objective system could be created using GUI state:
```lua

Gui.state.objectives = {
    "Objective 1",
    "Objective 2",
    "Objective 3",
    "Objective 4",
}
local objectiveLayout = gusgui.Elements.VLayoutForEach({
   -- Run a creation function for each item in the objectives state.
   type = "foreach",
   stateVal = "objectives",
   -- Returns text elements with the content "Objective 1", "Objective 2", "Objective 3", "Objective 4"
   func = function(objective)
      return gusgui.Elements.Text({
        value = objective,
      })
   end,
   -- Read the objectives state and display new objectives every 10 frames. calculateEveryNFrames should be set higher when generating a large amount of 
   -- elements, as calculating every frame may reduce performance.
   calculateEveryNFrames = 10
})
```
## Advanced element layouting and positioning
### Manually setting an element's Z
A GUI element's Z is calculated as `ElementDepthInTree * 10`. For example, the root node of a GUI would have a Z of 10, as it is 1 node deep in the GUI. A child of that root node would have a Z of 20, as it is 2 nodes deep in the tree.<br>
To manually set an element's Z set the `Element.config.overrideZ` property. Values greater than 100000000 render above the Noita GUI. <br>
### Centring an element in its parent horizontally.
To centre an element in its parent, calculate the margin values using `ParentWidth` and `ElemWidth` state:
```lua
gusgui.Elements.VLayout({
    drawBorder = true,
    drawBackground = true,
    overrideWidth = 100, -- This layout has a width of 100, so we want to centre its children.
    children = {gusgui.Elements.Text({
        value = "Some text",
        drawBorder = true,
        drawBackground = true,
        padding = 3,
        margin = {
            left = Gui:StateMultiply(Gui:StateSubtract(Gui:ParentWidth("inner"), Gui:ElemWidth("total")), 0.5)
        }
    })}
})
```
### Centring an element in its parent vertically.
To centre an element in its parent, calculate the margin values using `ParentHeight` and `Height` state:
```lua
gusgui.Elements.HLayout({
    drawBorder = true,
    drawBackground = true,
    overrideHeight = 100, -- This layout has a height of 100, so we want to centre its children.
    children = {gusgui.Elements.Text({
        value = "Some text",
        drawBorder = true,
        drawBackground = true,
        padding = 3,
        margin = {
            top = Gui:StateMultiply(Gui:StateSubtract(Gui:ParentHeight("inner"), Gui:ElemHeight("total")), 0.5)
        }
    })}
})
```
### Creating a dialogue box in the centre of the screen.
To create a dialogue box in the centre of the screen, create a container layout that uses the ScreenWidth/Height state: 
```lua 
local container = Gui:AddElement(gusgui.Elements.VLayout({
    overrideWidth = Gui:ScreenWidth(),
    overrideHeight = Gui:ScreenHeight(),
    horizontalAlign = 0.5,
    verticalAlign = 0.5
}))
local dialogueBox = YOUR DIALOGUE BOX
container:AddChild(dialogueBox)
```
## Event listeners
GUSGUI has multiple event listeners which can be attached to elements.
### onHover(element: GuiElement, state: GuiState)
Executed every frame when the element is being hovered over.
### onBeforeRender(element: GuiElement, state: GuiState)
Executed before the element starts rendering.
### onAfterRender(element: GuiElement, state: GuiState) 
Executed after the element has finished rendering.