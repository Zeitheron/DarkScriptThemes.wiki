## With the power of DarkScript you can customize GUIs in real time like never before! But most importantly, you need to know it in order to work with it. So here are basis of dark scripting...
### The basis
#

If you want to keep your source code clean, make sure to use whitespaced lines and comments.

Whitespaced lines are basically empty lines with no text.

Comment lines **must** start with hash tag (#).

Whitespaced lines and comment lines are NOT skipped by parsed, but skipped while compiling. This means that after decompiling your script, you would see everything back in the same order, but without empty lines and comment lines.

### Small note when writing your scripts: please order meta instructions in following order:
* version
* bid (browser id, you'll receive one after creating an issue)
* id
* name
* description
* icon
* authors
* dependencies

#
# Data Types
#

You are going to see various arguments along the way, here is the explanation to all of them:
* `<int>` - natural number; Example: `1`
* `<string>` - a line of text; Example: `Hello World`
* `<jstring>` - a JSON-encoded string; Example: `"Hello, \"World\""`
* `<string array>` - a JSON array of string values; Example: `["ic2", "solarflux"]`
* `<(any) hex>` - a hexademical value. In our language specifies a color; Example: `#FFFFFF` (white color), `0x000000` (black color)
* `<texture predicate>` is a string with format of `namespace:path`, can start with and/or end with an asterisk (*) to allow wildcard; Example: `minecraft:textures/gui/*`, `*:textures/gui/*`
* `<texture>` is a string with format of `namespace:path`, must be pointint to a single resource; Example: `"scalinghealth:textures/gui/hud.png"`
* `<class range>` is a string format of `path.to.class`, can start with and/or end with an asterisk (*) to allow wildcard; Example: `ic2.core.*`
* `<rect>` is a rectangle. Generic syntax is `rect(x, y, width, height)`, OR `rectX<int>(x, y, width, height)`;
* * ...where `x`, `y`, `widht`, `height` - numbers with floating point. (Support for basic calculations)
* * In case of `rectX<int>`, use the texture size that you are editing, and specify the original coordinates.
* * * Otherwise, the `x+width` and `y+height` must be in range of (0;1]
* * Examples: `rect(0, 0, 1, 0.5)`, `rect(0, 0, 1, 128 / 256)`, `rectX256(0, 0, 256, 128)`

#
### Constants
#
This feature is very new. Constants are essentialy pre-text replacements.

Defining a constant is easy:

`const name: value;`

This example creates a constant with name `name` and a value of `value`.

To paste this constant anywhere, use `$name`.

(While parsing the script, constant value are going to be replaced with whatever is stored in them, and THEN the line will be parsed.

#
### Meta-tags in DarkScript
#

These tags are used to make your script look awesome, and function correctly.

### Version
After you've created a script file in `.minecraft/config/DarkThemeMod/styles/<name>.ds`, the first thing you **must** write is following:

`version <int>;`

These versions allow to specify the version of your script. Without it, your script is never going to work.
### ID
When you want to write advanced scripts you may be interested in adding an id to the script. It may be any text, and the way you write it is following:

`id <string>;`

(MUST-have parameter for submitting to browser)
### Name
You probably want a fancy display name of your script in the script list, right?

In that case, you should also add your display name:

`name <jstring>;`

(MUST-have parameter for submitting to browser)
### Description
If you want to let people know what your awesome script does, add description to it!

`description <jstring>;`

...you may have up to 2 lines, separated with `\n`

(MUST-have parameter for submitting to browser)
### Icon
Want to make your script more memorable? Specify an icon using a URL.

`icon <jstring>;`

...please use as less redirects as possible to prevent potential issues with loading icon.

(MUST-have parameter for submitting to browser)
### Authors
In most cases, a user doesn't care about this (let's be honest, you probably rarely look at the mod author), but still, specifying yourself (or a few authors, if you developed a script together) would be awesome! Let the world know about you!

`authors <string array>;`

(MUST-have parameter for submitting to browser)
### Mod dependencies
If your script applies changes to various mod(s), you are going to need to specify the Mod ID(s) of the affected mods. This value is used when auto-downloading scripts from browser at startup to help optimize the game automagically.

`require mod <jstring>;`

...use if your mod requires ONLY one mod.

OR

`require mods <string array>;`
* **Be careful! the difference between this and previous variant has an extra letter in word "mods"**

(Optional with better-to-have parameter for submitting to browser. If your script requires a mod or two, this parameter is MUST-have as well)

#
### Now moving onto the actual scripting...
#

The rest of features are optional.
While the only required-to-run option in the entire language is `version`, we still suggest you to fill out all parameters above to customize your mod and make it more eye-appealing in script list.

### Color
While this is the most basic function, it is a key function of the entire DarkScript. It is used to replace a specified hex color in all included guis (we'll look into including a bit later) to another color.

`color <src hex> -> <dst hex>;`

...where <src hex> is a hex value of a source color

...where <dst hex> is a hex value of a resulting color (after transformation)
### Text Color
This instruction allows to replace any specified color, like in `color` instruction, but for text.

`text color <src hex> -> <dst hex>;`

...where <src hex> is a hex value of a source text color

...where <dst hex> is a hex value of a resulting text color (after transformation)
### Include
This instruction allows you to include non-standart textures in the processing list.

`include <resource predicate>;`

...where **<resource predicate>** is a string with:
* Format of `namespace:path`.
* Can start with and/or end with an asterisk (*) to allow wildcard.
* Example: `include minecraft:textures/gui/*;` : Includes ALL minecraft GUI textures to process list.
* Example: `include *:textures/gui/*;` : Includes ALL GUI textures from ANY mod.
### Exclude
This instruction allows you to exclude already included textures from the processing list.

`exclude <resource predicate>;`
### Include GUI
This instruction may be a little bit confusing. This intruction force-whitelists a specified class range into text transformation. This should be used when you want to transform text in a GUI, but after adding `text color` instruction the GUI still doesn't change color.

`text transform in <class range>;`

...where **<class range>** is a string with:
* Format of `path.to.class`.
* Can start with and/or end with an asterisk (*) to allow wildcard.
* Example: `text transform in ic2.core.*;` : Includes IC2 GUI to text transform list.
### Exclude GUI
This instruction is opposite to the previous. It blacklists a GUI for text transformer, leaving it "as-is".

`prevent text transform in <class range>;`

...where **<class range>** is a string with:
* Format of `path.to.class`.
* Can start with and/or end with an asterisk (*) to allow wildcard.
* Example: `text transform in ic2.core.*;` : Excludes ALL IC2 GUI from text transform list.
### Texture-specific (optionally area-bound) coloring
This instruction allows to transform color ONLY in a certain texture, optionally in a rectangle.

`in <texture> color <src hex> -> <dst hex>;`

(for the entire texture)

OR

`in <rect> of <texture> color #<src hex> -> #<dst hex>;`

(for a specific rectangle in a texture)
### Area include
This instruction allows to include the specified rectangle in texture to processing list. If this is called, the texture mod processing will be turned to blacklisting, and this rectangle is going to be whitelisted.

`in <texture> include <rect>;`
### Area exclude
This instruction prevents a certain rectangle in a texture from being processed.

`in <texture> exclude <rect>;`
### Color fill
This instruction allows to fill a certain rectangle with specified color in a texture.

`in <texture> fill color <color hex> within <rect>;`
### Render texture in texture
This instruction renders a source texture into destination texture from specified area to a rectangle.

`from <src rect> of <src texture> render to <dst texture> within <dst rect>;`

OPTIONAL: You can add `gfx:render=fancy`, `gfx:render=fast`, `gfx:aa=on` or `gfx:aa=off` (in the end of the line, before `;`) to toggle properties:
* aa: anti-alias (in most cases doesn't affect anything)
* render: render quality. If set to fast, will render pixelated textures. Fancy makes it interpolate pixels. Use cases: if you need to make a small texture appear bigger elsewhere, use fast method. Otherwise use fancy.

#
### Extra instructions
#

### Include Sources
This instruction, if present, will include source code in the Compiled Dark Script file.

`include sources;`

(NOTE: this instruction is not allowed while submitting to Script Browser)


...and that's about it! This covers all instructions in DarkScripting as of latest version of DarkThemeMod.