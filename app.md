# Application Plugins

The main difference with the language plugins is that they do not interact with the buffer and the user as he/she codes.

## settings.json

This settings only declare a file type and version number. The file type must bee an empty string.

```json
{
	"ftype": "",
	"version": "1.0.0"
}
```

The applications plugins are more window, dialog driven and could implement useful functionalities that are not meant to be implement inside the editor, to give some examples:

* Git plugin
* A file manager plugin
* A chat plugin for coders group
* Integration to SVN, GitLab, GitHub
* Access to calendars
* Send an email, or
* Any thing you think it would be useful and handy to have close to the editor

### Framework

* The framework is on its first stage, provides enough widgets to be functional.
* Is flexible enough to allow layouts and show and hide elements.
* Is not intended to create a full complex application or a video game, is basically an utility to allow the editor to have complementary programs that enhance the editor as a full application.
* Some missing widgets can be simulated with the use of the basic ones. To see examples of this look at the code of micromenu.go
  - There are functions that use labels to simulate menus or the dirview uses the formated text of every option to draw a basic tree. With folders and document icons.

You can download and install the test plugin from the Plugin manager

![Test Plugin](images/2019/09/test-plugin.png)

## test.lua

This is the code and I will try to walk you through it.

**What it does in general**

* Sets up a key binding `Shift 12` to open a dialog
* Adds an icon to the toolbar to access the same dialog
* Adds elements to a Dialog, and waits until the user clicks the "Ok button"
* On "Ok" button click.
  - Gets the values selected by user in a dictionary table
  - prints the values selected to the Log
* To access the Loggin history type: `[Ctrl-E]log[Enter]`


```lua
VERSION="1.0.0"

local myapp = nil
local writesettings = false

-- INIT PLUGIN

if GetPluginOption("test","version") == nil then
	AddPluginOption("test","version", VERSION)
	writesettings = true
elseif GetPluginOption("test","version") ~= VERSION then
	SetPluginOption("test","version", VERSION)
	writesettings = true
end

if writesettings then
	WritePluginSettings("test")
end

-- END INIT


function application()
	myapp = PluginGetApp()
	if myapp == nil  then
		return
	end
	myapp:New("test-app")
	width = 55
	height = 10

	myapp:AddStyle("def","#ffffff,#262626")
	myapp:AddStyle("red","bold #ff0000,#262626")
	myapp:AddStyle("green","underline #00ff00,#262626")

	f = myapp:AddFrame("f", -1, -1, width, height, "relative")

	f:AddWindowBox("test", "Test Plugin", 0, 0, width, height, true, ButtonFinish, "def","")
	f:AddWindowTextBox("name","Name: ","","",1,2,12,10,nil,"def","")
	f:AddWindowLabel("lblstudies","Your studies",1,4,nil,"red","")
	f:AddWindowRadio("study","Elementary","1",1,5,false,nil,"def","")
	f:AddWindowRadio("study","Highschool","2",1,6,true,nil,"def","")
	f:AddWindowRadio("study","Other","3",1,7,false,nil,"def","")

	f:AddWindowLabel("likes","What you like",20,4,nil,"green","")
	f:AddWindowCheckBox("like","Swim","Sw",20,5,false,nil,"def","")
	f:AddWindowCheckBox("like","TV","Tv",20,6,false,nil,"def","")
	f:AddWindowCheckBox("like","Games","Gm",20,7,false,nil,"def","")

	f:AddWindowSelect("sh","Favorite super hero: ","Antman","Antman|Batman|Catwoman|Iron man|Superman|Thor|Zorro",22,2,0,1,nil,"def","")

	f:AddWindowButton("OK"," Ok button ","ok",width-16, height-1,nil,"","test.ButtonFinish")

	PluginRunApp(myapp)
end

function ButtonFinish(name, value, event, when, x, y)
	if event ~= "mouse-click1" then
		return true
	end
	if when == "POST" then
		return true
	end
	messenger:AddLog("Values selected by user")
	values = GetLuaTable(myapp:GetValuesAsString())
	for k,v in pairs(values) do
		messenger:AddLog(k .. ":" .. v)
	end
	PluginStopApp(myapp)
	myapp = nil
end

-- Start your plugin

function Load()
	BindKey("F24", "test.application")
	PluginAddIcon("😀","test.application")
end

Load()

```

**Load**

* Binds the key Shift 12 the the function application
* Then it inserts a new Icon on the toolbar, and it declares a callback to the same function application.

```lua
function Load()
	BindKey("F24", "test.application")
	PluginAddIcon("😀","test.application")
end

Load()
```

**application**

* It creates a layout to display a form

```lua

function application()
-- Create an app object to build hour form
	myapp = PluginGetApp()
-- If value is nil, something went wrong, abort
	if myapp == nil  then
		return
	end
-- Give a unique name to your app
	myapp:New("test-app")
	width = 55
	height = 10

-- Create styles to use on widgets later
	myapp:AddStyle("def","#ffffff,#262626")
	myapp:AddStyle("red","bold #ff0000,#262626")
	myapp:AddStyle("green","underline #00ff00,#262626")

-- Create a frame (1)
	f = myapp:AddFrame("f", -1, -1, width, height, "relative")

-- Attach elements to the selected frame (2)
	f:AddWindowBox("test", "Test Plugin", 0, 0, width, height, true, ButtonFinish, "def","")
	f:AddWindowTextBox("name","Name: ","","",1,2,12,10,nil,"def","")
	f:AddWindowLabel("lblstudies","Your studies",1,4,nil,"red","")
	f:AddWindowRadio("study","Elementary","1",1,5,false,nil,"def","")
	f:AddWindowRadio("study","Highschool","2",1,6,true,nil,"def","")
	f:AddWindowRadio("study","Other","3",1,7,false,nil,"def","")

	f:AddWindowLabel("likes","What you like",20,4,nil,"green","")
	f:AddWindowCheckBox("like","Swim","Sw",20,5,false,nil,"def","")
	f:AddWindowCheckBox("like","TV","Tv",20,6,false,nil,"def","")
	f:AddWindowCheckBox("like","Games","Gm",20,7,false,nil,"def","")

	f:AddWindowSelect("sh","Favorite super hero: ","Antman","Antman|Batman|Catwoman|Iron man|Superman|Thor|Zorro",22,2,0,1,nil,"def","")

	f:AddWindowButton("OK"," Ok button ","ok",width-16, height-1,nil,"","test.ButtonFinish")

-- Run the application
	PluginRunApp(myapp)
end
```

**Run the application**

* When the application runs, all the editor becomes unresponsive, except for the escape key, all events are directed to the plugin.
* So is important to make sure your plugin does not enter into and infinite loop.
* If at any moment you need the editor to update you must create the following call:
  - `ResetFrames()`
  - This call will repaint everything including the editor. If called to often in a cicle, the screen will flicker.

**Finish**

When the user clics on the "OK" Button the function "ButtonFinished" gets called

* To recover the Values
    - `values = GetLuaTable(myapp:GetValuesAsString())`

I could never receive the values directly as a map[string]string.

So the solution above had to be implemented to receive the values as strings and then convert to a dictionary splitting the string.

When you are done: Run PluginStop, to return control to the editor and not freeze the user interface as if it hanged.

```lua
function ButtonFinish(name, value, event, when, x, y)
	if event ~= "mouse-click1" then
		return true
	end
	if when == "POST" then
		return true
	end
	messenger:AddLog("Values selected by user")
	values = GetLuaTable(myapp:GetValuesAsString())
	for k,v in pairs(values) do
		messenger:AddLog(k .. ":" .. v)
	end
	PluginStopApp(myapp)
	myapp = nil
end
```

---

# Reference to Objects and Functions

### MicroApp : myapp

```lua
func (a *MicroApp) AddFrame(name string, top, left, width, height int, position string) *Frame
func (a *MicroApp) AddStyle(name, style string)
func (a *MicroApp) ClearScreen()
func (a *MicroApp) Debug(msg string, x, y int)
func (a *MicroApp) DrawAll()
func (a *MicroApp) GetActiveElement(name string) *AppElement
func (a *MicroApp) GetValuesAsString() string
func (a *MicroApp) GetValues() map[string]string
func (a *MicroApp) PrintAbsolute(msg string, x, y int, style *tcell.Style)
func (a *MicroApp) Reset()
func (a *MicroApp) ResetFrames()
func (a *MicroApp) Resize()
```

## Frames

**AddFrame**

- top, left : define the top left corner, on absolute coordinates of the entire window it also becomes the relative point to redraw the frame if there are resize events.
    - ` a , b` : top at a rows from top , left at b columns from left
    - `-1 , -1` : Center Horizontal and Vertical : top , left are calculated
    - `-1 , n` : Center window vertical, position left n columns from the left : top is calculated
    - `n , -1` : Position window n rows from the top, Center window horizontally : left is calculated
- width, height : Define the clickable area of the frame. Clicks outside this area, close the application.
- position
    - `relative` : on resize events, maintain the position relative to the original position
    - `absolute` : on resize events, keep the window where it was originally painted
    - `close   ` : on resize events, close the window

**Concept of the clickable area**

- **Clickable area**
    - Is defined by the square formed by the values : top, left, width , height. **Plus**, all the elements that are attached to the Frame (event it they are outside the clickable area)
    - If an element, is outside the clickable area it will be displayed and if a click is received the element will catch the event, and the application will remain open.
    - All this means that you could have a frame with a width and height of 1,1, and elements scattered on the screen. As long as the client clicks an element, the app will remain open if he/she clics in between 2 of them the app will close. You can see an example of how to use this functionality looking at the go code micromenu.go on the function SelFileType
    - Frames are transparent : They do not show any borders or background

In the test plugin we have this AddFrame instruction

```lua
f = myapp:AddFrame("f", -1, -1, width, height, "relative")
f:AddWindowBox("test", "Test Plugin", 0, 0, width, height, true, ButtonFinish, "def","")
```

- It says: Center : Vertical and Horizontal . top , left = -1,-1. Width 50 , Height 10
- And then we draw a Box to see the clickable area and have a title on the box
- You can see the clickable area as the yellow square in the next picture

![clickable area](images/2019/09/clickable-area.png)

You can have more than one frame, each frame holds its own widgets
A frame might be visible or hidden. This way you can have more than one and show the one you need to the user.

All elements inside the frame are drawn with coordinates relative to the top left position of the frame. So the top left corner of a frame has a coordinate of (0,0). And the coordinate of the bottom, right corner is (height,bottom)

Positioning elements in the frame:

- You can not use negative coordinates, so you can draw only in the direction of the arrows in the image.
- You may position elements past the width , height. But if a user clics in between your frame and that element, the window will close.

**Methods**

```go
func (f *Frame) AddWindowBox(name, title string, x, y, width, height int, border bool, callback func(string, string, string, string, int, int) bool, style, luacallback string)
func (f *Frame) AddWindowButton(name, label, button_type string, x, y int, callback func(string, string, string, string, int, int) bool, style, luacallback string)
func (f *Frame) AddWindowCheckBox(name, label, value string, x, y int, checked bool, callback func(string, string, string, string, int, int) bool, style, luacallback string)
func (f *Frame) AddWindowLabel(name, label string, x, y int, callback func(string, string, string, string, int, int) bool, style, luacallback string)
func (f *Frame) AddWindowRadio(name, label, value string, x, y int, checked bool, callback func(string, string, string, string, int, int) bool, style, luacallback string)
func (f *Frame) AddWindowSelect(name, label, value string, options string, x, y, width, height int, callback func(string, string, string, string, int, int) bool, style, luacallback string) bool
func (f *Frame) AddWindowTextArea(name, label, value string, x, y, columns, rows int, readonly bool, callback func(string, string, string, string, int, int) bool, style, luacallback string)
func (f *Frame) AddWindowTextBox(name, label, value, value_type string, x, y, width, maxlength int, callback func(string, string, string, string, int, int) bool, style, luacallback string)
func (f *Frame) ChangeFrame(top, left, width, height int, position string)
func (f *Frame) DeleteElement(k string)
func (f *Frame) GetChecked(k string) bool
func (f *Frame) GetgName(k string) string
func (f *Frame) GetiKey(k string) int
func (f *Frame) GetLabel(k string) string
func (f *Frame) GetPos(k string) Loc
func (f *Frame) GetValue(k string) string
func (f *Frame) GetVisible(k string) bool
func (f *Frame) Print(msg string, x, y int, style *tcell.Style)
func (f *Frame) PrintStyle(msg string, x, y int, estyle *tcell.Style)
func (f *Frame) SetCheked(k string, v bool)
func (f *Frame) SetFocus(k, where string)
func (f *Frame) SetFocusNextInputElement(k string)
func (f *Frame) SetFocusPreviousInputElement(k string)
func (f *Frame) SetgName(k, v string)
func (f *Frame) SetiKey(k string, v int)
func (f *Frame) SetIndex(k string, v int)
func (f *Frame) SetLabel(k, v string)
func (f *Frame) SetPos(k string, v Loc)
func (f *Frame) SetValue(k, v string)
func (f *Frame) SetVisible(k string, v bool)
func (f *Frame) Show(v bool)
```

## Elements

Elements are created using the frame methods. If you have created web forms, the interface emulates the same concepts: name, values, checked, etc.

Values to pass:

- **name** : the name of the element. You will receive the value of that element in a dictionary: {name} = value
- **title** : Boxes draw this title on the top left, it can be empty
- **x,y** : The row,col position starting from 0,0
- **widht, height** : depends on each element.
    - windowboxe, textarea : have both
    - textbox : widht
- **callback** : should always be `nil`. This is the callback function for go. If you place a value the application will panic
- **luacallback** : string of the form `plugin name:function name`
- **style** : string with the name of a previously created Style (AddStyle)
- **label** : A legend to display (none editable).
    - checkbox, radio: placed at the right of the checkbox or radio
    - textbox : placed on the left of the textbox
    - select : placed on the left of the textbox
    - It can be omited, you may use the label element and checkox, radio, etc. to create a different layout

## Callbacks

```go
function MyFuncName(name, value, event, when, x, y) bool
```
- **name** : The elements name that created the event
- **value** : Current value of that element
- **event** : string with the following values
    - mouse-click[1,2,3] (after press and release)
    - mouse-doubleclick[1,2,3]
    - mosemove
    - mouse-over
    - mouse-out
    - mouse-button[1,2,3] (press)
    - mouse-wheel[Up,Down]
    - A single Rune : means a key (A,B,c,T,...)
    - More then 1 letter a key combination (Alt-1, Enter, ...)
        - Enter, Home, End
        - Tab, BackTab
        - Delete, Backspace2
        - Arrows : Left, Right, Up, Down
        - PgUp, PgDown
- **when** : PRE , POST
    - `PRES` : if your return false. The event will be blocked
    - `POST` : event has already taken place, check the result
- **x, y** : position where it happend on relative coordinates in the frame
- It must return a boolean value on return
