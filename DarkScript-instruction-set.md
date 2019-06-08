## With the power of DarkScript you can customize GUIs in real time like never before! But most importantly, you need to know it in order to work with it. So here are basis of dark scripting...
### The basis
#

If you want to keep your source code clean, make sure to use whitespaced lines and comments.

Whitespaced lines are basically empty lines with no text.

Comment lines **must** start with hash tag (#).

Whitespaced lines and comment lines are NOT skipped by parsed, but skipped while compiling. This means that after decompiling your script, you would see everything back in the same order, but without empty lines and comment lines.

#
### Meta-tags in DarkScript
#

These tags are used to make your script look awesome, and function correctly.

### Version
After you've created a script file in `.minecraft/config/DarkThemeMod/styles/<name>.ds`, the first thing you **must** write is following:

`version <long>;`

...where **<long>** is a natural number, starting from 1.

These versions allow to specify the version of your script. Without it, your script is never going to work.
### ID
When you want to write advanced scripts you may be interested in adding an id to the script. It may be any text, and the way you write it is following:

`id <string>;`

...where **<string>** is the id of your script.

(MUST-have parameter for submitting to browser)
### Name
You probably want a fancy display name of your script in the script list, right?

In that case, you should also add your display name:

`name "<string>";`

...where **<string>** is the display name.
* The content inside quotes is treated like a JSON string.

(MUST-have parameter for submitting to browser)
### Description
If you want to let people know what your awesome script does, add description to it!

`description "<string>";`

...where **<string>** is the description.
* The content inside quotes is treated like a JSON string.
* You may have up to 2 lines, separated with \n

(MUST-have parameter for submitting to browser)
### Icon
Want to make your script more memorable? Specify an icon using a URL.

`icon "<string>";`

...where **<string>** is the URL for an icon.
* The content inside quotes is treated like a JSON string.
* Please use as less redirects as possible to prevent potential issues with loading icon.

(MUST-have parameter for submitting to browser)
### Authors
In most cases, a user doesn't care about this (let's be honest, you probably rarely look at the mod author), but still, specifying yourself (or a few authors, if you developed a script together) would be awesome! Let the world know about you!

`authors <string array>;`

...where **<string array>** is a JSON array that contains authors in strings, separated with commas.
* Example: `authors ["Zeitheron", "direwolf20"];`

(MUST-have parameter for submitting to browser)
### Mod dependencies
If your script applies changes to various mod(s), you are going to need to specify the Mod ID(s) of the affected mods. This value is used when auto-downloading scripts from browser at startup to help optimize the game automagically.

`require mod <string>;`

...where **<string>** is the required modid.
* The content inside quotes is treated like a JSON string.
* Use if your mod requires ONLY one mod.

OR

`require mods <string array>;`
* **Be careful! the difference between this and previous variant has an extra letter in word "mods"**

...where **<string array>** is a JSON array that contains required modids in strings, separated with commas.
* Example: `require mods ["ic2", "thaumcraft"];`

(Optional with better-to-have parameter for submitting to browser. If your script requires a mod or two, this parameter is MUST-have as well)

#
### Now moving onto the actual scripting...
#

The rest of features are optional.
While the only required-to-run option in the entire language is `version`, we still suggest you to fill out all parameters above to customize your mod and make it more eye-appealing in script list.

### Color
While this is the most basic function, it is a key function of the entire DarkScript. It is used to replace a specified hex color in all included guis (we'll look into including a bit later) to another color.

`color #<src hex> -> #<dst hex>;`

...where <src hex> is a hex value (ex. `FFFFF` - white) of a source color

...where <dst hex> is a hex value (ex. `FFFFF` - white) of a resulting color (after transformation)
### Include
This instruction allows you to include non-standart textures in the processing list.

`include <resource predicate>;`

...where **<resource predicate>** is a string with:
* Format of `namespace:path`.
* Can start with and/or end with an asterisk (*) to allow wildcard.
* Example: `include minecraft:textures/gui/*;` : Includes ALL minecraft GUI textures to process list.
* Example: `include *:textures/gui/*;` : Includes ALL GUI textures from ANY mod.