**A GUSGUI instance is returned by `gusgui.Create()`, and contains methods and properties that affect the entire GUI.**

## Methods
**Gui:AddElement(elem: GuiElement) -> GuiElement**<br>
The AddElement method adds a new root node to the GUI. `elem` must be a Layout element.<br>

**Gui:GetElementById(id: string) -> GuiElement | nil**<br>
The GetElementById method searches the entire GUI for an element with the specified ID, and returns it. Returns nil if no element is found.<br>

**Gui:Render() -> nil**<br>
Renders the GUI for one frame. Must be called once every frame, so should be placed in `OnWorldPostUpdate`<br>

**Gui:Destroy() -> nil**<br>
Deletes the gui instance.<br>

**Gui:StateValue(statePath: string) -> table**<br>
Returns a table that allows an element property to be bound to a value in the GUI state.<br>

**Gui:GlobalValue(globalName: string) -> table**<br>
Returns a table that allows an element property to be bound to a value in the Globals API.<br>

**Gui:ScreenWidth() -> table**<br>
Returns a table that allows an element property to be bound to the current screen width. Useful for tasks such as centring dialogue boxes.

**Gui:ScreenHeight() -> table**<br>
Returns a table that allows an element property to be bound to the current screen height. Useful for tasks such as centring dialogue boxes.

**Gui:GetState(statePath: string) -> any**<br>
The GetState method reads a value from the gui state, where statePath is the path to the value to fetch.      
For example, `statePath = "config/objectives/colour"` would fetch `Gui.state.config.objectives.colour`<br>

## Properties
**Gui.tree: table**<br>
A table containing the tree of all elements in the GUI. Can be read directly, but must not be edited directly.<br>
**Gui.state: table**<br>
The current GUI state. Can be edited directly.<br>
**Gui.ids: table**<br>
An table containing the current registered element IDs. Used to prevent ID conflicts. Can be read to check that an element with a specific ID doesn't already exist. `Gui.ids["ID THAT ALREADY EXISTS"] == true`, while `Gui.ids["ID THAT DOESN'T EXIST"] == nil`. Should not be edited.<br>
**Gui.guiobj: Noita GUI object**<br>
The GUI object used for rendering with the Noita GUI API. Should not be edited.<br>
**Gui.framenum: number**<br>
The current frame number. Is the same as `GameGetFrameNum()`. Should not be edited.<br>
**Gui.screenWorldX: number, Gui.screenWorldY: number**<br>
The current X and Y of the camera. Can be used to make a GUI element display in an in-world location.<br>
