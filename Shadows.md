# Shadows

Shadows are an important part of Material-Design. They give depth to object and make them feel part of our world.

![Shadow image](https://github.com/Positive07/material-love/blob/master/images/shadows.png)

Computing shadows is kinda expensive on the hardware, that is why instead of using a shader I went for 9 patch. 9 patch is the technique used in older Android devices (pre L) to render the shadows (more info in the Nine Patch page).

## Z-Depth

Shadows in Material Design increase their sizes to tell that an object is on top of others, this is called z-depth.

In order to simulate this effect the library provides 5 levels of depth, you can access through the `depth` parameter.

![Z-Depth images](https://github.com/Positive07/material-love/blob/master/images/depths.png)

Take into account that you are limited to this 5 levels, you CAN'T use a floating point value to get an intermediate depth, they are presets and they are integers, from 1 to 5.

## How do I use shadows?

If you are using all the libraries, using shadow in your project is super easy, you should check [this][1] instead.

If you just want shadows, you must follow the following guide:

First you need to require the `shadow.lua` file into your project which returns a table with the shadow information

```lua
local shadow = require "material-love.libs.shadow" ("material-love/assets")
```

Then you need to process this table with `nine.process` which returns the shadow patch object.

In order to do this you first nide to require `nine.lua`.

```lua
local nine = require "material-love.libs.nine"
shadow = nine.process(shadow)
```

That is it, now you can use shadows in your project using the following function:

```lua
nine.draw(shadow,x,y,w,h,center,pad,depth)
```

or it's equivalent method

```lua
shadow:draw(x,y,w,h,center,pad,depth)
```

* PatchObject `shadow`: Is the shadow patch object generated before.
* Numbers `x,y`: This are the `x` and `y` position of the box.
* Numbers `w,h`: This two values are equal to the `width` and the `height`.
* Boolean `center` (defaults to `false`): Whether or not the center (a white image) should be drawn.
* Boolean `pad` (defaults to `false`): Whether padding should be taken into account (it's cero though, nothing will change).
* Number `depth` (defaults to `1`): Is the Z-Depth described above

##Shapes
Shadows are just 2D box drop-shadows they can't do custom shapes.

You could somewhat trick the eye by drawing the object on top with a higher width/height (as I do with rounded corners rectangles).

But you couldn't use that with circles, for example, because it would look wrong (for that check FAB instead).

##Files

This files are required in order to use shadows in your project, be sure to have them all

* libs/shadow.lua
* libs/nine.lua 
* assets/shadow-1.png
* assets/shadow-2.png
* assets/shadow-3.png
* assets/shadow-4.png
* assets/shadow-5.png

[1]:https://github.com/Positive07/material-love/wiki/Material-Love#Shadows