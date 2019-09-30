# Plugin reference manual

Thank you for your interest in mi-ide plugins tutorial.

**Please, if you find that I missed explaining a "key" information to to do something, share so I can update the instructions for others**

There are 2 types of plugins:

* Language Plugins
* [Aplications Plugins](app.md)

It is important to read all the information for Language Plugins to know how to setup an Application Plugin.

## Plugin Ecosystem

The LUA VM used in mi-ide https://github.com/yuin/gopher-lua it has no utf8 support, there is a shared library with some useful utf8 routines in : `configDir/libs/shared.lua`

This library is loaded at startup and is shared among all plugins so all developer can use it. It currently holds this routines,

    --utf8 implementations of : len, sub, replace
    function utf8len (s)
    function utf8sub (s, i, j)
    function utf8replace (s, mapping)

    -- Used to transform a string into a table
    -- string must be: name=value\nname=value\n...
    function GetLuaTable(s)
    -- Split function to help GetLuaTable
    function gsplit(s, delimiter)

_Submit any Lua functions that you think it would be useful to have shared_

**Recommended**

Install the snippets plugin, there is a partial list of snippets to insert functions that interface with mi-ide.

* To insert a snippet, type the snippet name and Alt-s
* The snnippets have the following name convention:
  - start with mi
  - followed by : v (view methods), b (buffer methods), c (cursor methods), opt (option methods)
* Example to insert a message: `mimsg[Alt-s]` will insert `messenger:Message("")`. With the cursor in the parenthesis section to type your message.

```
snippet mioptget
    GetPluginOption("${1:plugin}","${2:option}")
snippet mioptset
    SetPluginOption("${1:plugin}","${2:option}")
snippet mioptadd
    AddPluginOption("${1:plugin}","${2:option}")
snippet mioptwrite
    WritePluginSettings("${1:plugin}")
snippet mivcurr
    CurView()
snippet mivreopen
    CurView():ReOpen()
snippet mimsg
    messenger:Message("${1:my message}")
snippet milog
    messenger:AddLog("${1:my message}")
snippet micgoloc
    view.Cursor:GotoLoc(${1:loc})
snippet micgetloc
    view.Cursor.Loc
```

### Debugin

* Open a Log split window with : `[Ctrl-E]log[Enter]`
* Add similar code to places in your code: `messenger:AddLog("value of i=",i)`
* The messages will show up on the log split window
* If you want to send a warning to your self or users:
  - messenger:Message("my message")
  - messenger:Success("my message")
  - messenger:Error("my message")
  - messenger:Information("my message")

# Language Plugins

They are called them language plugins, because they will interact with the buffer and the user.

And **the goal of language plugins should be to enhanced experience of coding a particular programming language**. Try to give a particular intelligence to the editor so the programmer can increase his/her proficiency, work better, reduce keystrokes, reduce mistakes, etc.  

Some examples of functionalities that enhance a particular language (file type)

- css plugin
    - compress : will remove new lines, spaces, etc, to compress a css file
    - decompress : add lines to css, so is more readable while we edit
- go plugin
    - adds gofmt on every save : to reformat the buffer and informe about errors.
- perl plugin
    - adds perl strict, no strict compilation on every save
    - a full buffer indentation
    - automatic addition of ";" at the end of the line if missing

>So every plugin adds functionalities that are useful to that particular language, and not others.

We are going to begin with an introduction to the necessary requirements to load and execute a language plugin.

First all language plugins must be inside a directory with the name of that language.

Second, inside there own directory they must provide 2 files to be able to load them into the editor correctly.

* An executable file, written in lua. And again it must have as its name the name of language or file type they are implementing.
* Also, a settings.json file. The settings.json file as a minimum must declare 2 values:
    * `version`: "1.2.4"
    * `filetype`: "php"  that will be the same one as the directory and the lua file.
        - Be aware that if you do not declare a language or you declare the wrong one, your plugin will not be called

Example of the most basic directory structure for a css plugin:

* css/
    - css.lua
    - settings.json

So, this will show us the first constraint in plugins.

* There can be only one plugin installed and loaded for each particular language
* If the repositories have 2 different implementation of a PHP plugin. A user can only have installed one of the two, but no both.

The benefit of this model for the hole system are:

* Avoids conflicts between plugins, where one could be adding something to the buffer and the next plugin undoing or duplicating the same action.
* It allows mi-ide to call only one plugin and not all of them for each interaction of the user on editor.
* It also releases the plugin programmers from having to check if the call being made is a valid one or not. Now you know that if your function has been called is because you have to attend that call.

## settings.json

Here we have 2 examples of settings.json

**css** : This settings only declare a file type and version number

```json
{
	"ftype": "css",
	"version": "1.0.0"
}
```

**perl** : This settings declare a file type, version, and 2 local plugin options
```json
{
    "addcomma": true,
    "ftype": "perl",
    "perlsyntaxstrict": false,
    "version": "1.0.0"
}
```
Each plugin now has its own options to save their information

The lua functions to interact with the plugin buffer are:

    GetPluginOption("ftype","setting to read")
    SetPluginOption("ftype","setting to set")
    AddPluginOption("ftype","setting to add")
    WritePluginSettings("ftype")  // write the settings to my settings file

## aplication.lua

As we mention before, your language application to be able to interact with a buffer must have the name of a valid file type. To be called, so if you name your application: super.lua
it will never be called when the user is interacting with a buffer.

The basic skeleton of a lua application is this:

**Init Section**

Try to start with all the necessary values and setup correctly. Checking for :

* First time run
* Last saved settings
* Update applied
* Create Keybindings and commands

```go

VERSION = "1.0.0"

-- Variables
local ErrorView = nil

-- Verify version and set it correctly

if GetPluginOption("perl","version") == nil then
	AddPluginOption("perl","version", VERSION)
	writesettings = true
elseif GetPluginOption("perl","version") ~= VERSION then
	SetPluginOption("perl","version", VERSION)
	writesettings = true
end

-- Get local options
if GetPluginOption("perl","perlsyntaxstrict") == nil then
	AddPluginOption("perl","perlsyntaxstrict", false)
	writesettings = true
end

-- Write settings if something has changed

if writesettings then
	WritePluginSettings("perl")
end

```
**Functions that implement your logic**

* Here you create your internal Functions

```go

function setbindings()
	BindKey("F12", "perl.togglestrict")
	BindKey("F11", "perl.formatbuffer")
	BindKey("F9", "perl.togglecommas")
end


function togglestrict()
	if GetPluginOption("perl","perlsyntaxstrict") == true then
		messenger:Message("perl Dirty")
		SetPluginOption("perl","perlsyntaxstrict",false)
	else
		messenger:Message("perl Strict")
		SetPluginOption("perl","perlsyntaxstrict",true)
	end
	WritePluginSettings("perl")
end

```

**Interface Section**

* The plugin will be called on any of the following events happen in the editor (this is a short list of the must important ones).

```go

-- Called before exiting : return false to abort
function preQuit(view)
end

function onSave(view)
end

-- Every time the view where your plugin should get ready
function onDisplayFocus(view,b)
    setbindings()
end

-- When the buffer is loaded
function onViewOpen(view)
end

function onBackspace(view)
end

function onRune(char,view)
end
```

**List of functions that can generate an onFunction event**

Important rules to remember

* If you call any of this functions back, you must call then like this : AddTab(false)
    - This is importante because the false flag tells mi-ide not to call you back in an infinite loop
- The plugin is called on 2 times for each of this events
    - preFuntionName : Called before the execution. If you return "false". That function will be aborted in mi-ide
    - onFunctionName : Called when mi-ide has done its work, the true false, returned is ignored at this point
- The most important calls are
    - OnViewOpen : you should set up any important starting status for a new buffer
    - onDisplayFocus : Each time your window received focus, get ready for new calls.
        - **Keys are limited and by default shared with each plugin. Reset your bindings at least**
        - **Every plugin has to reset its bindings on every onDisplayFocus()**
    - preQuit: When the user is about to exit, if you need to clean up something this is when

**View object functions, and callback events**

```go
func (v *View) AddTab(usePlugin bool) bool
func (v *View) Backspace(usePlugin bool) bool
func (v *View) Center(usePlugin bool) bool
func (v *View) ClearStatus(usePlugin bool) bool
func (v *View) CommandMode(usePlugin bool) bool
func (v *View) CopyToCloud(usePlugin bool) bool
func (v *View) Copy(usePlugin bool) bool
func (v *View) CursorDown(usePlugin bool) bool
func (v *View) CursorEnd(usePlugin bool) bool
func (v *View) CursorLeft(usePlugin bool) bool
func (v *View) CursorPageDown(usePlugin bool) bool
func (v *View) CursorPageUp(usePlugin bool) bool
func (v *View) CursorRight(usePlugin bool) bool
func (v *View) CursorStart(usePlugin bool) bool
func (v *View) CursorUp(usePlugin bool) bool
func (v *View) CutLine(usePlugin bool) bool
func (v *View) CutToCloud(usePlugin bool) bool
func (v *View) Cut(usePlugin bool) bool
func (v *View) DeleteLine(usePlugin bool) bool
func (v *View) Delete(usePlugin bool) bool
func (v *View) DeleteWordLeft(usePlugin bool) bool
func (v *View) DeleteWordRight(usePlugin bool) bool
func (v *View) DuplicateLine(usePlugin bool) bool
func (v *View) EndOfLine(usePlugin bool) bool
func (v *View) End(usePlugin bool) bool
func (v *View) Escape(usePlugin bool) bool
func (v *View) FindDialog(usePlugin bool) bool
func (v *View) FindNext(usePlugin bool) bool
func (v *View) FindPrevious(usePlugin bool) bool
func (v *View) HSplitBinding(usePlugin bool) bool
func (v *View) IndentSelection(usePlugin bool) bool
func (v *View) InsertNewline(usePlugin bool) bool
func (v *View) InsertSpace(usePlugin bool) bool
func (v *View) InsertTab(usePlugin bool) bool
func (v *View) JumpLine(usePlugin bool) bool
func (v *View) JumpToMatchingBrace(usePlugin bool) bool
func (v *View) MouseMultiCursor(usePlugin bool, e *tcell.EventMouse) bool
func (v *View) MousePress(usePlugin bool, e *tcell.EventMouse) bool
func (v *View) MoveLinesDown(usePlugin bool) bool
func (v *View) MoveLinesUp(usePlugin bool) bool
func (v *View) NextSplit(usePlugin bool) bool
func (v *View) NextTab(usePlugin bool) bool
func (v *View) OpenDirView(usePlugin bool) bool
func (v *View) OpenFile(usePlugin bool) bool
func (v *View) OutdentLine(usePlugin bool) bool
func (v *View) OutdentSelection(usePlugin bool) bool
func (v *View) PageDown(usePlugin bool) bool
func (v *View) PageUp(usePlugin bool) bool
func (v *View) ParagraphNext(usePlugin bool) bool
func (v *View) ParagraphPrevious(usePlugin bool) bool
func (v *View) PasteCloud(usePlugin bool) bool
func (v *View) Paste(usePlugin bool) bool
func (v *View) PreviousSplit(usePlugin bool) bool
func (v *View) PreviousTab(usePlugin bool) bool
func (v *View) QuitAll(usePlugin bool) bool
func (v *View) QuitOthers(usePlugin bool) bool
func (v *View) Quit(usePlugin bool) bool
func (v *View) Redo(usePlugin bool) bool
func (v *View) RemoveAllMultiCursors(usePlugin bool) bool
func (v *View) RemoveMultiCursor(usePlugin bool) bool
func (v *View) Retab(usePlugin bool) bool
func (v *View) SafeQuit(usePlugin bool) bool
func (v *View) SaveAll(usePlugin bool) bool
func (v *View) SaveAs(usePlugin bool) bool
func (v *View) Save(usePlugin bool) bool
func (v *View) ScrollDownAction(usePlugin bool) bool
func (v *View) ScrollUpAction(usePlugin bool) bool
func (v *View) SearchDialog(usePlugin bool) bool
func (v *View) SelectAll(usePlugin bool) bool
func (v *View) SelectDown(usePlugin bool) bool
func (v *View) SelectLeft(usePlugin bool) bool
func (v *View) SelectLine(usePlugin bool) bool
func (v *View) SelectPageDown(usePlugin bool) bool
func (v *View) SelectPageUp(usePlugin bool) bool
func (v *View) SelectRight(usePlugin bool) bool
func (v *View) SelectToEndOfLine(usePlugin bool) bool
func (v *View) SelectToEnd(usePlugin bool) bool
func (v *View) SelectToStartOfLine(usePlugin bool) bool
func (v *View) SelectToStart(usePlugin bool) bool
func (v *View) SelectUp(usePlugin bool) bool
func (v *View) SelectWordLeft(usePlugin bool) bool
func (v *View) SelectWordRight(usePlugin bool) bool
func (v *View) ShellMode(usePlugin bool) bool
func (v *View) SkipMultiCursor(usePlugin bool) bool
func (v *View) SpawnMultiCursorSelect(usePlugin bool) bool
func (v *View) SpawnMultiCursor(usePlugin bool) bool
func (v *View) StartOfLine(usePlugin bool) bool
func (v *View) Start(usePlugin bool) bool
func (v *View) Suspend(usePlugin bool) bool
func (v *View) ToggleHelp(usePlugin bool) bool
func (v *View) ToggleOverwriteMode(usePlugin bool) bool
func (v *View) ToggleRuler(usePlugin bool) bool
func (v *View) ToggleSoftWrap(usePlugin bool) bool
func (v *View) Undo(usePlugin bool) bool
func (v *View) Unsplit(usePlugin bool) bool
func (v *View) VSplitBinding(usePlugin bool) bool
func (v *View) WordLeft(usePlugin bool) bool
func (v *View) WordRight(usePlugin bool) bool
func onDisplayFocus(* View)

```

**mi-ide Functions**

```go
L.SetGlobal("import", luar.New(L, Import))
L.SetGlobal("OS", luar.New(L, CurrEnv.OS))
L.SetGlobal("tabs", luar.New(L, tabs))
L.SetGlobal("GetTabs", luar.New(L, func())) []*Tab
L.SetGlobal("curTab", luar.New(L, curTab))
L.SetGlobal("messenger", luar.New(L, messenger))
L.SetGlobal("GetOption", luar.New(L, GetOption))
L.SetGlobal("AddPluginOption", luar.New(L, AddPluginOption))
L.SetGlobal("SetPluginOption", luar.New(L, SetPluginOption))
L.SetGlobal("GetPluginOption", luar.New(L, GetPluginOption))
L.SetGlobal("WritePluginSettings", luar.New(L, WritePluginSettings))
L.SetGlobal("PluginGetApp", luar.New(L, PluginGetApp))
L.SetGlobal("PluginRunApp", luar.New(L, PluginRunApp))
L.SetGlobal("PluginStopApp", luar.New(L, PluginStopApp))
L.SetGlobal("PluginAddIcon", luar.New(L, PluginAddIcon))
L.SetGlobal("StringToStyle", luar.New(L, StringToStyle))
L.SetGlobal("SetLocalOption", luar.New(L, SetLocalOption))
L.SetGlobal("BindKey", luar.New(L, BindKey))
L.SetGlobal("MakeCommand", luar.New(L, MakeCommand))
L.SetGlobal("CurView", luar.New(L, CurView))
L.SetGlobal("IsWordChar", luar.New(L, IsWordChar))
L.SetGlobal("HandleCommand", luar.New(L, HandleCommand))
L.SetGlobal("HandleShellCommand", luar.New(L, HandleShellCommand))
L.SetGlobal("ExecCommand", luar.New(L, ExecCommand))
L.SetGlobal("RunShellCommand", luar.New(L, RunShellCommand))
L.SetGlobal("RunBackgroundShell", luar.New(L, RunBackgroundShell))
L.SetGlobal("RunInteractiveShell", luar.New(L, RunInteractiveShell))
L.SetGlobal("TermEmuSupported", luar.New(L, TermEmuSupported))
L.SetGlobal("RunTermEmulator", luar.New(L, RunTermEmulator))
L.SetGlobal("GetLeadingWhitespace", luar.New(L, GetLeadingWhitespace))
L.SetGlobal("MakeCompletion", luar.New(L, MakeCompletion))
L.SetGlobal("NewBuffer", luar.New(L, NewBufferFromString))
L.SetGlobal("NewBufferFromFile", luar.New(L, NewBufferFromFile))
L.SetGlobal("RuneStr", luar.New(L, func(r rune))) string
L.SetGlobal("Loc", luar.New(L, func(x, y int))) Loc
L.SetGlobal("WorkingDirectory", luar.New(L, os.Getwd))
L.SetGlobal("JoinPaths", luar.New(L, filepath.Join))
L.SetGlobal("DirectoryName", luar.New(L, filepath.Dir))
L.SetGlobal("configDir", luar.New(L, configDir))
L.SetGlobal("Reload", luar.New(L, LoadAll))
L.SetGlobal("ByteOffset", luar.New(L, ByteOffset))
L.SetGlobal("ToCharPos", luar.New(L, ToCharPos))
L.SetGlobal("JobStart", luar.New(L, JobStart))
L.SetGlobal("JobSpawn", luar.New(L, JobSpawn))
L.SetGlobal("JobSend", luar.New(L, JobSend))
L.SetGlobal("JobStop", luar.New(L, JobStop))
L.SetGlobal("ReadRuntimeFile", luar.New(L, PluginReadRuntimeFile))
L.SetGlobal("ListRuntimeFiles", luar.New(L, PluginListRuntimeFiles))
L.SetGlobal("AddRuntimeFile", luar.New(L, PluginAddRuntimeFile))
L.SetGlobal("AddRuntimeFilesFromDirectory", luar.New(L, PluginAddRuntimeFilesFromDirectory))
L.SetGlobal("AddRuntimeFileFromMemory", luar.New(L, PluginAddRuntimeFileFromMemory))
L.SetGlobal("import", luar.New(L, Import))

```

**Buffer functions**

* They are accesible by : `view.Buf:function` , `CurView():buf`

```go
func (b *Buffer) ChangeIndentation(cfrom, cto string, nfrom, nto int)
func (b *Buffer) CheckModTime()
func (b *Buffer) clearCursors()
func (b *Buffer) ClearMatches()
func (b *Buffer) deleteToEnd(start Loc)
func (b *Buffer) End() Loc
func (b *Buffer) FileType() string
func (b *Buffer) FindMatchingBrace(braceType [2]rune, start Loc) Loc
func (b *Buffer) GetFileSettings(filename string)
func (b *Buffer) GetName() string
func (b *Buffer) IndentString() string
func (b *Buffer) insert(pos Loc, value []byte)
func (b *Buffer) Len() (n int)
func (b *Buffer) LineBytes(n int) []byte
func (b *Buffer) Line(n int) string
func (b *Buffer) LineRunes(n int) []rune
func (b *Buffer) LinesNum() int
func (b *Buffer) Lines(start, end int) []string
func (b *Buffer) LoadPluginOption()
func (b *Buffer) MergeCursors()
func (b *Buffer) Modified() bool
func (b *Buffer) MoveLinesDown(start int, end int)
func (b *Buffer) MoveLinesUp(start int, end int)
func (b *Buffer) remove(start, end Loc) string
func (b *Buffer) RemoveTrailingSpace(pos Loc)
func (b *Buffer) ReOpen()
func (b *Buffer) RetryOnceSaveAs(filename string) error
func (b *Buffer) RuneAt(loc Loc) rune
func (b *Buffer) SaveAs(filename string) error
func (b *Buffer) Save() error
func (b *Buffer) Serialize() error
func (b *Buffer) SmartIndent(Start, Stop Loc, once bool)
func (b *Buffer) Start() Loc
func (b *Buffer) Update()
func (b *Buffer) UpdateCursors()
func (b *Buffer) UpdateRules()

```

## A special kind of language Plugin

In some rare cases, we have some plugins that are a general application for any language.
In this special case we have the "Snippets Plugin".

The snippets plugin needs to have interaction with "any" language , because it will insert snippets for any particular language.

There are not many type of this kind of plugin, but if you come with the need to create one, this are the rules.

### settings.json

The file type is an *

```json
{
	"ftype": "*",
	"version": "1.0.0"
}
```

* Be respectful with your interaction with other plugins.
* Do not impose general rules to the formating, or coding that could cause problems with languages


Continue to : [Aplications Plugin Reference](app.md)
