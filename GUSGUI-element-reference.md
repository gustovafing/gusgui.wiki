## Element construction
To create an element, call the init function for the element type. For example: `gusgui.Elements.Text()`<br>
The init function takes a table param that contains config options for the element. Different types of elements have element specific config options.<br>
The init function returns an element, which can then be placed in the gui tree.
## Config options
**Element config is edited by accessing `Element.config`**<br>
**All base config options are optional, but some elements may have required options**<br>
**Config options marked as [no state] cannot be given state values, and must be set with a predefined value.**
#### id - string
The unique ID of the element.<br>
**ID is not stored as `Element.config.id`, but is stored as `Element.id`**<br>
**IMPORTANT: Setting an id is recommended for all elements as many functions, such as `RemoveChild`, search based on ID value.**
#### class - string
The classes the element has, as a comma-separated list.<br>
**Class is not stored as `Element.config.class`, but is stored as `Element.class`**<br>
#### drawBorder - boolean
If the element should have a border drawn around it.
Default value is false.
#### drawBackground - boolean
If the element should have a background drawn behind it.
Default value is false.
#### hidden - boolean
If the element should be hidden.
Default value is false.
#### overrideWidth - number
Override the width of the element. Only works when it is greater than the content width.
Default value is 0.
#### overrideHeight - number
Override the height of the element. Only works when it is greater than the content height.
Default value is 0.
#### horizontalAlign - number
Works when overrideWidth is set. Where to align the element within the overriden width. Setting it to 0 aligns left, 0.5 centres the element, and 1 aligns right. Must be between 0 and 1. Default value is 0.
#### verticalAlign - number
Works when overrideHeight is set. Where to align the element within the overriden height. Setting it to 0 aligns top, 0.5 centres the element, and 1 aligns bottom. Must be between 0 and 1. Default value is 0.
#### overrideZ - number
Set an explicit z-index for the element. Values greater than 100000000 will be rendered above the normal Noita GUI.
#### margin - {top = number, left = number, bottom = number, right = number} | number
Margin is a table that specifies the margins of the element. If a margin value is not set, it defaults to 0.<br>
Setting margin as `margin = 5` is a shorthand for `margin = {top = 5, bottom = 5, left = 5, right = 5}`<br>
Margin cannot be directly set to a state value, top/left/bottom/right must be set separately.
#### padding - {top = number, left = number, bottom = number, right = number} | number
Padding is a table that specifies the internal padding of the element. If a padding value is not set, it defaults to 0.<br>
Setting padding as `padding = 5` is a shorthand for `padding = {top = 5, bottom = 5, left = 5, right = 5}`<br>
Padding cannot be directly set to a state value, top/left/bottom/right must be set separately.
#### colour - {number, number, number}
Specify the colour for elements. Provided as an rgb value, such as `{255,255,255}`<br>
Default value is {255,255,255}<br>
Colour cannot be directly set to a state value, r/g/b must be set separately.
#### onHover - function(element, state) [no state]
A function to be called when the element is being hovered over. Is called with two args: The element, and GUI state.
#### hover - table of config options
Hover specifies alternative config options to be used when the element is being hovered over.
This element configuration would change text colour when it is being hovered over:
```lua
gusgui.Elements.Text({
  value = "Hello, World!",
  hover = {
    colour = {240,230,140}
  }
})
```
## Methods
#### GuiElement:GetDepthInTree() -> number
Returns how deep in the GUI tree the element is.
#### GuiElement:AddChild(child: GuiElement) -> GuiElement
Add a child to the element. Returns the child added.
#### GuiElement:RemoveChild(childID: string) -> self
Removes a child that has the specified ID.
#### GuiElement:Remove() -> nil
Deletes the element.
#### GuiElement:Render() -> nil
Starts rendering the element. **There are almost no reasons to manually call this, unless you are implementing a custom `Gui:Render` function**
#### GuiElement:Draw() -> nil
Starts rendering the inner content of the element. **There are almost no reasons to manually call this, as `GuiElement:Render()` runs this.**
#### GuiElement:GetElementSize() -> {baseW: number, baseH: number, width: number, height: number, paddingW: number, paddingH: number, offsetX: number, offsetY: number}
Returns the calculated size of the element.<br> All values except for width and height aren't very useful, as they are only needed for internal calculations.<br>
Width and height does not include margins.
## Properties
#### id - string
The ID of the element. Element IDs can only be set during element construction, and should not be changed after construction.
#### uid - number
The UID of the element. UIDs are assigned automatically on element construction.
#### gui - GUSGUI Instance
The gusgui instance the element is part of.
#### children - table
An array of the elements children. **Should not be edited directly.** To edit an element's children, use the `Add/RemoveChild` methods.
#### config - table
The current element configuration. Can contain any of the config options listed on this page, and some options used by specific element types.
#### _config - table
A readonly table containing the calculated element config for this frame. Can be used to get the frame-specific config for the element, taking into account factors such as hover config.