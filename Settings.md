# Settings
The _settings.cfg_ file will be created automatically when you run LoGiVi for the first time. You can use it to simply modify some aspects of LoGiVi.

## Table of contents
- [Format](#format)
- [Key Bindings](#key-bindings)
- [Default File](#default-file)

## Format
The file format is based on the [INI-Format](http://en.wikipedia.org/wiki/INI_file). It divides the config file in different sections and uses _key = value_ lines for the different settings.

### Sections
A section is surrounded by square brackets and looks like this

```
[section]
```
Section headers are essential for LoGiVi and therefore shouldn't be removed or renamed.

### Comments
Comment lines start with a semicolon:

```
; This is a comment
```
In the default config file you will find some comment lines showing examples of how to add custom values. As a rule of thumb you can remove all lines starting with a semicolon if they annoy you. Of course you can also add your own comments.

### Keys and values

Key and value (_key = value_) lines are where you can actually change the default settings of LoGiVi. Keys describe the type of value you are going to change and what it stands for in the program.

As an example the following line will make LoGiVi start in fullscreen mode by default:

```
fullscreen = true
```

Changing its value to false will launch LoGiVi in windowed mode instead.

Some keys allow multiple values (i.e. colors or keybindings). Multiple values are separated by commas.
 
```
; Change background color to a dark grey.
backgroundColor = 50, 50, 50
```

## Key Bindings
In the key binding section you can assign custom keys to certain commands. Each command can have more than one keys.



## Default File
This is the current default config file.

```
; -------------------------------
; LoGiVi - Configuration File
; -------------------------------

[aliases]
; email = author

[avatars]
; author = urlToAvatar

[colors]
; .lua = 255, 0, 0

[repositories]
; project = path/to/repository

[options]
mode = default
autoplay = true
showFileList = true
showAuthors = true
showLabels = true
showTimeline = true
commitDelay = 0.2
edgeWidth = 5
backgroundColor = 0, 0, 0
removeTmpFiles = false
screenWidth = 0
screenHeight = 0
fullscreen = true
fullscreenType = desktop
vsync = true
msaa = 0
display = 1

[keyBindings]
camera_n = w
camera_w = a
camera_s = s
camera_e = d
camera_rotateL = q
camera_rotateR = e
camera_zoomIn  = +, up
camera_zoomOut = -, down

toggleAuthors  = 1
toggleFileList = 2
toggleLabels   = 3
toggleTimeline = 4

toggleSimulation = space
toggleRewind     = backspace
loadNextCommit   = right
loadPrevCommit   = left

toggleFullscreen = f

exit = escape

```