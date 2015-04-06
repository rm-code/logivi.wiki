# Configuration File
Several different options can be set in the config.lua file which will be created in the save directory of LoGiVi (the same one in which you have to place the git logs).

## Table of contents
- [Using aliases](#using-aliases)
- [Using avatars](#using-avatars)
- [Options](#options)
	- [showFileList](#showfilelist)
	- [showAuthors](#showauthors)
	- [showLabels](#showlabels)
	- [commitDelay](#commitdelay)
	- [edgeWidth](#edgewidth)
	- [backgroundColor](#backgroundcolor)
	- [removeTmpFiles](#removetmpfiles)
	- [screenWidth & screenHeight](#screenwidth-&-screenheight)
	- [fullscreen](#fullscreen)
- [Default file](#default-file)

## Using aliases
LoGiVi allows you to specify aliases for authors. This means that the author will be listed under a different name than in the git repository.

This can be used to hide real names from the public, or to prevent the same author from being listed multiple times under different names.

```lua
aliases = {
    -- ['NameToReplace'] = 'ReplaceWith',
    ['HanSolo'] = 'Han Solo',
    ['han_shot_first'] = 'Han Solo',
};
```
You can specify as many aliases as you want to. Make sure you don't forget the comma at the end of each line.

## Using avatars
LoGivi also allows you to specify an avatar for every author. This works quite similar to how aliases are used.

```lua
avatars = {
    -- ['user'] = 'UrlToAvatar',
    ['Han Solo'] = 'http://img1.wikia.nocookie.net/__cb20100129155042/starwars/images/0/01/Hansoloprofile.jpg',
    ['Chewbacca'] = 'avatars/chewy.png',
};
```

If the url points to a web address, LoGiVi will attempt to download the image and use it as an avatar. If the url points to a local image (path has to be relative to the folder in which the config file is located) LoGiVi will try to load it.

If no avatar is set for a user, or the loading of an avatar has failed a default avatar will be used.

## Options
#### showFileList
Determines wether the file overview should be visible or not.

#### showAuthors
Determines wether authors should be visible or not.

#### showLabels
Determines wether folder names should be visible or not.

#### commitDelay
This is the amount of time LoGiVi should wait before loading a new commit.

#### edgeWidth
The width of edges between nodes.

#### backgroundColor
This field takes a table with RGB values which is then used as a background color in LoGiVi.

#### removeTmpFiles
Determines wether or not to remove any created temporary files (like downloaded avatars).

#### screenWidth & screenHeight
These fields determine the window size.

#### fullscreen
Wether to run LoGiVi in fullscreen mode or not.

## Default file
This is the default file which will be created the first time LoGiVi is run or when no config file can be found.
```lua
-- ------------------------------- --
-- LoGiVi - Configuration File.    --
-- ------------------------------- --

return {
    -- Associates an email address with a author. This name will
    -- then be used instead of the one found in the git log.
    aliases = {
        -- ['email'] = 'Author',
    },
    -- Assigns an avatar to an author.
    avatars = {
        -- ['author'] = 'urlToAvatar',
    },
    options = {
        showFileList = true,
        showAuthors = true,
        showLabels = true,
        commitDelay = 0.2,
        edgeWidth = 5,
        backgroundColor = { 0, 0, 0 },
        removeTmpFiles = false,
        screenWidth = 800,
        screenHeight = 600,
        fullscreen = false,
        fullscreenType = 'desktop',
        vsync = true,
        msaa = 0,
        display = 1,
    },

    -- See https://love2d.org/wiki/KeyConstant for a list of possible keycodes.
    keyBindings = {
        camera_n = 'w',          -- Move camera up
        camera_w = 'a',          -- Move camera left
        camera_s = 's',          -- Move camera down
        camera_e = 'd',          -- Move camera right
        camera_rotateL = 'q',    -- Rotate camera left
        camera_rotateR = 'e',    -- Rotate camera right
        camera_zoomIn  = '+',    -- Zoom in
        camera_zoomOut = '-',    -- Zoom out

        toggleAuthors = '1',     -- Hide / Show authors
        toggleFileList = '2',    -- Hide / Show file panel
        toggleLabels = '3',      -- Hide / Show folder labels

        toggleSimulation = ' ',  -- Stop / Play the simulation
        loadNextCommit = 'right',    -- Manually load the next commit
        loadPrevCommit = 'left',     -- Manually load the previous commit
    },
};
```