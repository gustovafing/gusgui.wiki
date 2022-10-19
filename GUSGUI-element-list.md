**This page lists all available GUSGUI elements, and lists their methods and config options.**<br>
**All elements contain the methods, config options and properties listed in [GUSGUI element reference](https://github.com/ofoxsmith/gusgui/wiki/GUSGUI-element-reference).**<br>
Config options marked as [no state] cannot be given state values, and must be set with a predefined value.
## (V/H)Layout
The Layout elements are the only elements that allow children, and are the primary element used to structure your GUI. VLayout elements organise children vertically, while HLayout elements organise children horizontally.<br>

![hlayout](https://user-images.githubusercontent.com/77560533/194681078-db4cf322-9085-489f-9a45-6eb8f106e124.png)<br>
*Diagram of a HLayout.*<br>

![vlayout](https://user-images.githubusercontent.com/77560533/194681167-183234d5-6968-45e3-b83b-4aefe57b0ccb.png)<br>
*Diagram of a VLayout.*<br>
### Config options
#### alignChildren - number
Where to align the element within its parent's width/height depending on layout type. Setting it to 0 aligns left/top, 0.5 centres the element, and 1 aligns right/bottom. Must be between 0 and 1. Default value is 0.
## (V/H)LayoutForEach
The LayoutForEach elements extend the normal Layout elements, but dynamically generate their children.
### Methods
#### LayoutForEach:CreateElements() -> nil
Regenerates the child elements.
### Config options
#### type - [executeNTimes | foreach] [no state]
Setting type to `executeNTimes` creates N amount of elements by calling the generator function with the current iteraction number as the `elem` arg, while setting type to `foreach` calls the generator function for each item in the provided state table, with the current item as the `elem` arg. <br>
#### func - function(elem) [no state]
Func is the generator function called to generate each element. It must return a GUI element.<br>
#### stateVal - string [no state]
Only applies if type is `foreach`. The state value to iterate over.<br>
#### numTimes - number [no state]
Only applies if type is `executeNTimes`. The number of times to call the generator function.<br>
#### calculateEveryNFrames - number [no state]
How often child elements should be generated. This should be set higher when generating a large amount of elements, as calculating every frame may reduce performance. Setting it to -1 means child elements will only be generated when `LayoutForEach:CreateElements` is manually called.
#### alignChildren - number
Where to align the element within its parent's width/height depending on layout type. Setting it to 0 aligns left/top, 0.5 centres the element, and 1 aligns right/bottom. Must be between 0 and 1. Default value is 0.
## Text
Renders some text.
### Config options
#### value - string
The text to display. The provided string can be interpolated with state values. For example, `value = "Hello, ${name}"` would render "Hello, Copi" if `Gui.state.name` was "Copi".
## Image
Displays an image.
### Config options
#### src - string
Src is the filepath of the image.<br>
#### scaleX - number
The image width will be scaled to this value. Default value is 1.<br>
#### scaleY - number
The image height will be scaled to this value. Default value is 1.<br>
## Button
Displays a button.
### Config options
#### text - string
The text to display as the button. The provided string can be interpolated with state values. For example, `value = "Hello, ${name}"` would render "Hello, Copi" if `Gui.state.name` was "Copi".<br>
#### onClick - function(element, state) [no state]
The function to be called when the button is clicked. Is called with two args: The element, and GUI state.<br>
## ImageButton
Displays a image that acts as a button.
### Config options
#### onClick - function(element, state) [no state]
The function to be called when the image is clicked. Is called with two args: The element, and GUI state.<br>
#### src - string
Src is the filepath of the image.<br>
#### scaleX - number
The image width will be scaled to this value. Default value is 1.<br>
#### scaleY - number
The image height will be scaled to this value. Default value is 1.<br>
## Checkbox
Displays a checkbox.
### Properties
#### value - bool
If the checkbox is checked or unchecked<br>
### Config options
#### defaultValue - bool
If the checkbox should initially be checked or unchecked.<br>
#### onToggle - function(element, state) [no state]
The function to be called when the checkbox is toggled. Is called with two args: The element, and GUI state.<br>
#### style - [text | image]
If style is "text" then the checkbox is rendered as `[*]` and `[ ]`. If style is ”image” then the checkbox is rendered as a 9x9 image. Default value is image.
## ProgressBar
Displays a ProgressBar / HealthBar
### Config options
#### width - number
The width of the ProgressBar. Default value is 50. **NOTE: Actual width is `width + 2`.**<br>
#### height - number
The height of the ProgressBar. Default value is 10. **NOTE: Actual height is `height + 2`.**<br>
#### value - number
The current value of the progress bar. Must be between 0 and 100. Default value is 100.<br>
#### barColour - [green | blue | yellow | white]
The colour of the progress bar. Default value is green. Is optional if customBarColourPath is specified.
#### customBarColourPath - string
A path to a nine piece that can be used as the bar colour. Must be a 9x9 image, with the middle 3x3 filled in with the desired colour. All other pixels must be transparent. Is optional if barColour is specified.
## Slider
Display a slider for numerical input.
### Properties
#### value - bool
The current value of the slider.<br>
### Config options
#### min - number
The minimum value of the slider input. Default value is 1.<br>
#### max - number
The maximum value of the slider input. Default value is 100.<br>
#### width - number
The width of the slider. Must be greater than 25. Default value is 25.<br>
#### defaultValue - number
The default value of the slider. When the slider is right-clicked, the value is set to this. Default value is 1.<br>
#### onChange - function(element, state) [no state]
The function to be called when value is changed. Is called with two args: The element, and GUI state.<br>
## TextInput 
Allows for input of text. Input works when the mouse is hovering over the input box. <br>
**NOTE: Is slightly buggy, but this can't be fixed**
### Properties
#### value - bool
The current text inputted.<br>
### Config options
#### width - number
The width of the text input. Must be greater than 25. Default value is 25.<br>
#### maxLength - number
The max length of inputted text. Default value is 50.<br>
#### onEdit - function(element, state) [no state]
The function to be called when the inputted text is changed. Is called with two args: The element, and GUI state.<br>