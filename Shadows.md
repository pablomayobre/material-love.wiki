# Shadows

Shadows are an important part of Material-Design. They give depth to object and make them feel part of our world.

![Shadow image](https://github.com/Positive07/material-love/blob/master/images/shadows.png)

Computing shadows is kinda expensive on the hardware, that is why instead of using a shader I went for 9 patch. 9 patch is the technique used in older Android devices (pre L) to render the shadows (more info in the Nine Patch page).

## How do I use shadows?

Just require the `shadow.lua` file into your project which returns a shadow patch

```lua
local shadow = require "material-love.assets.shadow"
```

Then you need to process this shadow patch with `nine.process` which returns the shadow object

```lua
local nine = require "material-love.nine"
shadow = nine.process(shadow)
```

That is it, now you can use shadows in your project using the following function:

```lua
nine.draw(shadow,x,y,w,h,center,false,depth)
```
* `shadow` is the object we made before.
* `x,y,w,h` are the x and y position of the box, the width and the height.
* `center` is a boolean, whether or not to draw the center (a white image). (Not Required, defaults to `false`)
* `depth` is the depth to use, also called the z-depths. (Not Required, defaults to `1`)

### Z-Depth

Shadows in Material Design increase their sizes to tell that an object is on top of others, this is called z-depth.

In order to simulate this effect we provide 5 images that you can use with the shadow patch using the image argument in nine.draw.

![Z-Depth images](https://github.com/Positive07/material-love/blob/master/images/depths.png)

You are limited to this images, you CAN'T use floating points to get an intermediate image, they are presets and they are integers, from 1 to 5.

## Shadow Patch Methods and Parameters

The shadow patch returned from `nine.process` has a method and a few parameters that might be useful:

####`shadow:draw`
This is a method that does the same thing as `nine.draw` but prettier, basically you can omit the `shadow` argument in the `nine.draw` function because it is passed as `self`

```lua
shadow:draw(x,y,w,h,center,false,depth)
```

####`shadow.assets`
This `table` contains all the images that can be used with the patch

####`shadow.default`
The default image to use when one is not specified in the draw method.

Default is `1`, but can be any number up to five, without decimals.

####`shadow.pad`
The padding to use, remember that false in the draw function? well that means that padding is ignored, if you put true instead then this table becomes usable.

This is basically how much bigger (or littler, if using negative numbers) the patch should be in respect to the w,h arguments.

The table holds 4 values which are the paddings for Top, Right, Bottom and Left.

####The rest

You shouldn't care about the rest since modifying them has no meaning and can break the library

##Shapes
Shadows are just 2D box drop-shadows they can't do custom shapes.

You could somewhat trick the eye by drawing the object on top with a higher width/height (as I do with rounded corners rectangles).

But you couldn't use that with circles, for example, because it would look wrong (for that check FAB instead).

##Files

This files are required in order to use shadows in your project, be sure to have them all

* assets/shadow.lua
* assets/shadow-1.png
* assets/shadow-2.png
* assets/shadow-3.png
* assets/shadow-4.png
* assets/shadow-5.png
* nine.lua 