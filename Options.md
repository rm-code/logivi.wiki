# Options
Several different options can be set in the config.lua file which will be created in the save directory of LoGiVi (the same one in which you have to place the git logs).

## Using aliases
LoGiVi allows you to specify aliases for authors. This means that the author will be listed under a different name than in the git repository.

This can be used to hide real names from the public, or to prevent the same author from being listed multiple times under different names.

LoGiVi will look for a file called __aliases.lua__, which needs to be in the same location as the log file. Creating an alias is pretty simple:

```lua
return {
    -- ['NameToReplace'] = 'ReplaceWith',
    ['HanSolo'] = 'Han Solo',
    ['han_shot_first'] = 'Han Solo',
};
```
You can specify as many aliases as you want to. Make sure you don't forget the comma at the end of each line.

## Using avatars
LoGivi also allows you to specify an avatar for every author. This works quite similar to how aliases are used.

LoGiVi will look for a file called __avatars.lua__, which needs to be in the same location as the log file. It has the following format:

```lua
return {
    -- ['user'] = 'UrlToAvatar',
    ['HanSolo'] = 'http://img1.wikia.nocookie.net/__cb20100129155042/starwars/images/0/01/Hansoloprofile.jpg',
};
```
If no avatar is set for a user, a default avatar will be used.
